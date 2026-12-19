import tkinter as tk
import customtkinter as ctk
from tkinter import filedialog, messagebox, ttk
import os
import json
import webbrowser
import array
import threading
import time
import ctypes
import pygame
import sounddevice as sd

# ---------- Палитра (строгая тёмная) ----------
BG = "#0B0E14"
PANEL = "#11151F"
PANEL_2 = "#161B29"
ROW_BG = "#131824"
ROW_HOVER = "#1A2133"
ROW_ACTIVE = "#2A1218"
ROW_ACTIVE_BORDER = "#E63946"
BTN = "#1C2333"
BTN_HOVER = "#273147"
ACCENT = "#E63946"
ACCENT_HOVER = "#FF4D5A"
GREEN = "#22C55E"
GREEN_HOVER = "#34D36B"
TEXT = "#F1F5F9"
TEXT_DIM = "#64748B"
BORDER = "#1E2638"
PILL_BG = "#3A151C"

CONFIG_PATH = os.path.join(os.path.dirname(os.path.abspath(__file__)), "config.json")

VB_CABLE_URL = "https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack45.zip"
VOICEMEETER_URL = "https://download.vb-audio.com/Download_CABLE/VoicemeeterSetup_v1091.zip"
BLACKHOLE_URL = "https://existential.audio/blackhole/"
PIPEWIRE_URL = "https://pipewire.org/"

ctk.set_appearance_mode("dark")
pygame.mixer.init()

root = ctk.CTk()
root.title("SoundANDpad // TERMINAL")
root.configure(fg_color=BG)
root.geometry("980x660")
root.resizable(False, False)

# ---------- Состояние ----------
current_path = None
selected_index = None
playing_sound_index = None
is_playing = False
binding_mode = None  # ("global", "play"/"stop")
first_run_done = False
anim_step = 0

global_bindings = {
    "play": 0x3B,   # F1
    "stop": 0x3C,   # F2
}
# Элемент: [name, path, duration_str]
sounds = []
volume_value = 75
selected_device = ""

# ---------- WinAPI: скан-коды ----------
user32 = ctypes.windll.user32

SCAN_NAMES = {
    0x01: "ESC", 0x02: "1", 0x03: "2", 0x04: "3", 0x05: "4",
    0x06: "5", 0x07: "6", 0x08: "7", 0x09: "8", 0x0A: "9",
    0x0B: "0", 0x0C: "-", 0x0D: "=", 0x0E: "BACKSPACE",
    0x0F: "TAB", 0x10: "Q", 0x11: "W", 0x12: "E", 0x13: "R",
    0x14: "T", 0x15: "Y", 0x16: "U", 0x17: "I", 0x18: "O",
    0x19: "P", 0x1A: "[", 0x1B: "]", 0x1C: "ENTER",
    0x1D: "LCTRL", 0x1E: "A", 0x1F: "S", 0x20: "D", 0x21: "F",
    0x22: "G", 0x23: "H", 0x24: "J", 0x25: "K", 0x26: "L",
    0x27: ";", 0x28: "'", 0x29: "`", 0x2A: "LSHIFT", 0x2B: "\\",
    0x2C: "Z", 0x2D: "X", 0x2E: "C", 0x2F: "V", 0x30: "B",
    0x31: "N", 0x32: "M", 0x33: ",", 0x34: ".", 0x35: "/",
    0x36: "RSHIFT", 0x37: "NUM*", 0x38: "LALT", 0x39: "SPACE",
    0x3A: "CAPS", 0x3B: "F1", 0x3C: "F2", 0x3D: "F3", 0x3E: "F4",
    0x3F: "F5", 0x40: "F6", 0x41: "F7", 0x42: "F8", 0x43: "F9",
    0x44: "F10", 0x45: "NUM", 0x46: "SCROLL", 0x47: "NUM7",
    0x48: "NUM8", 0x49: "NUM9", 0x4A: "NUM-", 0x4B: "NUM4",
    0x4C: "NUM5", 0x4D: "NUM6", 0x4E: "NUM+", 0x4F: "NUM1",
    0x50: "NUM2", 0x51: "NUM3", 0x52: "NUM0", 0x53: "NUM.",
    0x54: "ALT+SYS", 0x57: "F11", 0x58: "F12",
    0x64: "F13", 0x65: "F14", 0x66: "F15", 0x67: "F16",
    0x68: "F17", 0x69: "F18", 0x6A: "F19", 0x6B: "F20",
    0x6C: "F21", 0x6D: "F22", 0x6E: "F23", 0x6F: "F24",
    0x11D: "RCTRL", 0x138: "RALT",
    0x147: "HOME", 0x148: "UP", 0x149: "PGUP", 0x14B: "LEFT",
    0x14D: "RIGHT", 0x14F: "END", 0x150: "DOWN", 0x151: "PGDN",
    0x152: "INSERT", 0x153: "DELETE",
}

def scan_name(scan):
    if not scan:
        return "—"
    return SCAN_NAMES.get(scan, f"0x{scan:02X}")

SCAN_TO_VKS = {}
for vk in range(1, 256):
    sc = user32.MapVirtualKeyW(vk, 0)
    if sc:
        SCAN_TO_VKS.setdefault(sc, []).append(vk)

def is_key_down_by_scan(scan):
    if not scan:
        return False
    vks = SCAN_TO_VKS.get(scan, [])
    for vk in vks:
        if user32.GetAsyncKeyState(vk) & 0x8000:
            return True
    return False

# ---------- Длительность ----------
def get_duration_str(path):
    try:
        snd = pygame.mixer.Sound(path)
        sec = int(round(snd.get_length()))
        return f"{sec // 60}:{sec % 60:02d}"
    except Exception:
        return "0:00"

# ---------- Устройства ----------
def get_output_devices():
    devices = []
    seen = set()
    try:
        for i, d in enumerate(sd.query_devices()):
            if d["max_output_channels"] > 0:
                name = d["name"]
                if name not in seen:
                    seen.add(name)
                    devices.append((i, name))
    except Exception:
        pass
    return devices

device_names = [name for _, name in get_output_devices()]
if not device_names:
    device_names = ["По умолчанию"]

cable_device = next((n for n in device_names if "CABLE Input" in n), None)

# ---------- Конфиг ----------
def save_config():
    data = {
        "global_bindings": global_bindings,
        "volume": int(vol_slider.get()),
        "device": device_var.get(),
        "sounds": sounds,
        "selected": selected_index,
        "first_run_done": first_run_done,
    }
    try:
        with open(CONFIG_PATH, "w", encoding="utf-8") as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
    except Exception as e:
        print("Не сохранилось:", e)

def load_config():
    global global_bindings, sounds, volume_value, selected_device, selected_index, first_run_done
    if not os.path.exists(CONFIG_PATH):
        return
    try:
        with open(CONFIG_PATH, "r", encoding="utf-8") as f:
            data = json.load(f)
        gb = data.get("global_bindings", {})
        for k in ("play", "stop"):
            if isinstance(gb.get(k), int):
                global_bindings[k] = gb[k]
        raw_sounds = data.get("sounds", [])
        loaded_sounds = []
        for item in raw_sounds:
            if len(item) >= 2 and os.path.exists(item[1]):
                name = item[0]
                path = item[1]
                dur = item[2] if len(item) >= 3 else get_duration_str(path)
                loaded_sounds.append([name, path, dur])
        sounds = loaded_sounds
        volume_value = data.get("volume", 75)
        selected_device = data.get("device", "")
        selected_index = data.get("selected", None)
        first_run_done = data.get("first_run_done", False)
    except Exception as e:
        print("Не загрузилось:", e)

# ---------- Управление воспроизведением ----------
def play_current():
    global is_playing, playing_sound_index
    if selected_index is None or not (0 <= selected_index < len(sounds)):
        return
    current_path = sounds[selected_index][1]
    try:
        pygame.mixer.music.load(current_path)
        pygame.mixer.music.set_volume(vol_slider.get())
        pygame.mixer.music.play()
        is_playing = True
        playing_sound_index = selected_index
        rebuild_list()
    except Exception as e:
        print("Ошибка воспроизведения:", e)

def stop_current():
    global is_playing, playing_sound_index
    pygame.mixer.music.stop()
    is_playing = False
    playing_sound_index = None
    rebuild_list()

def test_sound():
    try:
        sample_rate = 22050
        n_samples = int(0.25 * sample_rate)
        arr = array.array("h", [int(32767 * 0.25 * (1 if (i // 8) % 2 == 0 else -1))
                                 for i in range(n_samples)])
        sound = pygame.mixer.Sound(buffer=arr.tobytes())
        sound.set_volume(vol_slider.get())
        sound.play()
    except Exception as e:
        print("Тест не сработал:", e)

def open_url(url):
    webbrowser.open(url)

# ---------- Фоновый опрос биндов (только ВКЛ/ВЫКЛ) ----------
pressed_state = {}
last_trigger = {}

def hotkey_loop():
    while True:
        now = time.time()
        for action, scan in list(global_bindings.items()):
            key_id = f"g_{action}"
            down = is_key_down_by_scan(scan)
            was = pressed_state.get(key_id, False)
            if down and not was:
                if now - last_trigger.get(key_id, 0) > 0.25:
                    last_trigger[key_id] = now
                    if action == "play":
                        play_current()
                    elif action == "stop":
                        stop_current()
            pressed_state[key_id] = down
        time.sleep(0.03)

# ---------- Верхняя панель ----------
header = ctk.CTkFrame(root, fg_color="transparent", height=64)
header.pack(fill="x", padx=18, pady=(14, 8))

logo_box = ctk.CTkFrame(header, width=42, height=42, corner_radius=10,
                        fg_color="#241319", border_width=1, border_color="#3B1D24")
logo_box.pack(side="left", padx=(0, 10))
logo_box.pack_propagate(False)
ctk.CTkLabel(logo_box, text="|||", font=("Segoe UI", 16, "bold"),
             text_color=ACCENT).pack(expand=True)

title_col = ctk.CTkFrame(header, fg_color="transparent")
title_col.pack(side="left")

title_row = ctk.CTkFrame(title_col, fg_color="transparent")
title_row.pack(anchor="w")

ctk.CTkLabel(title_row, text="SoundANDpad", font=("Segoe UI", 18, "bold"),
             text_color=TEXT).pack(side="left")
ctk.CTkLabel(title_row, text=" TERMINAL ", font=("Consolas", 10, "bold"),
             fg_color=PANEL_2, text_color=TEXT_DIM, corner_radius=4).pack(side="left", padx=8)

status_lbl = ctk.CTkLabel(
    title_col,
    text="● CABLE ACTIVE" if cable_device else "● NO CABLE",
    font=("Consolas", 10, "bold"),
    text_color=GREEN if cable_device else ACCENT
)
status_lbl.pack(anchor="w")

search_var = tk.StringVar()
search_entry = ctk.CTkEntry(
    header, textvariable=search_var, placeholder_text="🔍 Поиск звука...",
    width=240, height=38, corner_radius=10, fg_color=PANEL,
    border_color=BORDER, border_width=1, text_color=TEXT,
    placeholder_text_color=TEXT_DIM, font=("Segoe UI", 12)
)
search_entry.pack(side="right", padx=(8, 0))

# ---------- Окно инструкции ----------
def show_guide():
    win = ctk.CTkToplevel(root)
    win.title("ИНСТРУКЦИЯ")
    win.configure(fg_color=PANEL)
    win.geometry("720x560")
    win.attributes("-topmost", True)
    win.resizable(False, False)

    ctk.CTkLabel(win, text="// НАСТРОЙКА ЗВУКА В ВОЙС (SoundANDpad)",
                 font=("Consolas", 16, "bold"), text_color=TEXT).pack(pady=(16, 8))

    tabs = ttk.Notebook(win)
    tabs.pack(fill="both", expand=True, padx=16, pady=8)

    style = ttk.Style(win)
    style.theme_use("default")
    style.configure("TNotebook", background=PANEL, borderwidth=0)
    style.configure("TNotebook.Tab", background=BTN, foreground=TEXT,
                    padding=(12, 8), font=("Consolas", 10, "bold"))
    style.map("TNotebook.Tab",
              background=[("selected", ACCENT)],
              foreground=[("selected", TEXT)])

    def make_tab(title, steps, url, btn_text):
        frame = ctk.CTkFrame(tabs, fg_color=PANEL, corner_radius=0)
        tabs.add(frame, text=title)
        ctk.CTkLabel(frame, text=steps, justify="left", anchor="w",
                     font=("Consolas", 11), text_color=TEXT).pack(
            fill="x", padx=16, pady=14
        )
        ctk.CTkButton(frame, text=btn_text, fg_color=ACCENT, hover_color=ACCENT_HOVER,
                      font=("Consolas", 11, "bold"), height=36, corner_radius=8,
                      command=lambda: open_url(url)).pack(anchor="w", padx=16, pady=6)

    make_tab(
        "Windows",
        "1. Нажми «СКАЧАТЬ VB-CABLE» — скачается архив.\n"
        "2. Распакуй и запусти VBCABLE_Setup_x64.exe от администратора.\n"
        "3. Нажми Install Driver, перезагрузи ПК.\n"
        "4. В SoundANDpad выбери устройство 'CABLE Input'.\n"
        "5. В Discord/Steam выбери микрофон 'CABLE Output'.\n"
        "6. Чтобы слышать звук самому — включи прослушивание\n"
        "   CABLE Output в настройках звука Windows.",
        VB_CABLE_URL, "СКАЧАТЬ VB-CABLE"
    )
    make_tab(
        "ГОЛОС + ПАД",
        "ВАЖНО: VB-Cable передаёт ТОЛЬКО звук SoundANDpad,\n"
        "твой голос в него не попадает. Нужен микшер Voicemeeter.\n\n"
        "1. Скачай Voicemeeter ниже, установи, перезагрузись.\n"
        "2. Запусти Voicemeeter (обычный, не Banana).\n"
        "3. В HARDWARE INPUT 1 выбери свой физический микрофон.\n"
        "4. На канале этого микрофона включи кнопку 'B1'.\n"
        "5. В SoundANDpad выбери вывод на 'CABLE Input'.\n"
        "6. В Discord/Steam выбери микрофон 'Voicemeeter Out B1'.\n"
        "7. Отключи в Discord шумоподавление и эхоподавление.\n\n"
        "Теперь в войсе слышны и твой голос, и звуки.",
        VOICEMEETER_URL, "СКАЧАТЬ VOICEMEETER"
    )
    make_tab(
        "macOS",
        "1. Установи BlackHole.\n"
        "2. В SoundANDpad выбери 'BlackHole 2ch'.\n"
        "3. В Discord/Steam выбери микрофон 'BlackHole 2ch'.",
        BLACKHOLE_URL, "СКАЧАТЬ BLACKHOLE"
    )
    make_tab(
        "Linux",
        "1. Используй PipeWire / PulseAudio.\n"
        "2. Создай виртуальный sink или Monitor source.\n"
        "3. В Discord/Steam выбери Monitor как микрофон.",
        PIPEWIRE_URL, "О PIPEWIRE"
    )

    def close_guide():
        global first_run_done
        first_run_done = True
        save_config()
        win.destroy()

    ctk.CTkButton(win, text="ПОНЯТНО", fg_color=GREEN, hover_color=GREEN_HOVER,
                  font=("Consolas", 11, "bold"), width=140, height=38,
                  corner_radius=8, command=close_guide).pack(pady=12)
    win.protocol("WM_DELETE_WINDOW", close_guide)

guide_btn = ctk.CTkButton(
    header, text="⚙ Инструкция", width=120, height=38, corner_radius=10,
    fg_color=PANEL, hover_color=BTN_HOVER, border_width=1, border_color=BORDER,
    text_color=TEXT, font=("Segoe UI", 12), command=show_guide
)
guide_btn.pack(side="right", padx=(8, 0))

# ---------- Таблица звуков ----------
table_card = ctk.CTkFrame(root, fg_color=PANEL, corner_radius=14,
                          border_width=1, border_color=BORDER)
table_card.pack(fill="both", expand=True, padx=18, pady=(4, 10))

thead = ctk.CTkFrame(table_card, fg_color="transparent", height=38)
thead.pack(fill="x", padx=12, pady=(10, 4))
thead.pack_propagate(False)

for text, width, anchor in [
    ("#", 44, "w"),
    ("НАЗВАНИЕ", 420, "w"),
    ("ДЛИТ.", 80, "center"),
    ("СТАТУС", 140, "e"),
]:
    ctk.CTkLabel(thead, text=text, width=width, anchor=anchor,
                 font=("Consolas", 10, "bold"), text_color=TEXT_DIM).pack(side="left", padx=4)

scroll = ctk.CTkScrollableFrame(table_card, fg_color="transparent", corner_radius=0)
scroll.pack(fill="both", expand=True, padx=8, pady=(0, 8))

def select_sound(index):
    global selected_index
    selected_index = index
    rebuild_list()
    save_config()

def start_bind(action, widget=None):
    global binding_mode
    binding_mode = ("global", action)
    if widget:
        widget.configure(text="...")

def rebuild_list():
    for w in scroll.winfo_children():
        w.destroy()

    query = search_var.get().strip().lower()
    visible_indices = []
    for idx, item in enumerate(sounds):
        name = item[0]
        if not query or query in name.lower():
            visible_indices.append(idx)

    for idx in visible_indices:
        name, path, dur = sounds[idx]
        selected = (idx == selected_index)
        is_row_playing = (idx == playing_sound_index and is_playing)

        bg = ROW_ACTIVE if is_row_playing else (ROW_HOVER if selected else ROW_BG)

        row = ctk.CTkFrame(scroll, fg_color=bg, corner_radius=8, height=46)
        row.pack(fill="x", padx=4, pady=3)
        row.pack_propagate(False)

        strip = ctk.CTkFrame(row, width=4, fg_color=ACCENT if (selected or is_row_playing) else "transparent",
                             corner_radius=2)
        strip.pack(side="left", fill="y", padx=(4, 0), pady=6)

        num_lbl = ctk.CTkLabel(row, text=f"{idx + 1:02d}", width=40, anchor="w",
                               font=("Consolas", 11, "bold"), text_color=TEXT_DIM)
        num_lbl.pack(side="left", padx=(8, 0))

        name_lbl = ctk.CTkLabel(row, text=name, width=420, anchor="w",
                                font=("Segoe UI", 12), text_color=TEXT)
        name_lbl.pack(side="left", padx=8)

        dur_lbl = ctk.CTkLabel(row, text=dur, width=70, anchor="center",
                               font=("Consolas", 11), text_color=TEXT_DIM)
        dur_lbl.pack(side="left", padx=8)

        status_wrap = ctk.CTkFrame(row, fg_color="transparent")
        status_wrap.pack(side="right", padx=(0, 12))

        if is_row_playing:
            bars = ["▂▄▆▇", "▃▅▇█", "▇█▅▃", "▄▆▇▂"][anim_step % 4]
            ctk.CTkLabel(status_wrap, text=bars, font=("Consolas", 12, "bold"),
                         text_color=ACCENT).pack(side="left", padx=(0, 6))
            ctk.CTkLabel(status_wrap, text=" ИГРАЕТ ", fg_color=ACCENT,
                         text_color="white", corner_radius=10,
                         font=("Consolas", 9, "bold"), height=22).pack(side="left")
        else:
            ctk.CTkLabel(status_wrap, text="—", font=("Consolas", 12),
                         text_color=TEXT_DIM).pack(side="right")

        for w in (row, strip, num_lbl, name_lbl, dur_lbl, status_wrap):
            w.bind("<Button-1>", lambda e, i=idx: select_sound(i))

search_var.trace_add("write", lambda *_: rebuild_list())

# ---------- Нижний док ----------
dock = ctk.CTkFrame(root, fg_color=PANEL, corner_radius=14,
                    border_width=1, border_color=BORDER, height=92)
dock.pack(fill="x", padx=18, pady=(0, 16))
dock.pack_propagate(False)

play_btn = ctk.CTkButton(dock, text="▶", width=46, height=46, corner_radius=23,
                         fg_color=GREEN, hover_color=GREEN_HOVER,
                         font=("Segoe UI", 18, "bold"), command=play_current)
play_btn.pack(side="left", padx=(16, 8), pady=20)

stop_btn = ctk.CTkButton(dock, text="■", width=46, height=46, corner_radius=23,
                         fg_color=ACCENT, hover_color=ACCENT_HOVER,
                         font=("Segoe UI", 16, "bold"), command=stop_current)
stop_btn.pack(side="left", padx=4, pady=20)

test_btn = ctk.CTkButton(dock, text="🔔", width=42, height=42, corner_radius=21,
                         fg_color=PANEL_2, hover_color=BTN_HOVER,
                         border_width=1, border_color=BORDER,
                         font=("Segoe UI", 15), command=test_sound)
test_btn.pack(side="left", padx=(10, 16), pady=20)

mid = ctk.CTkFrame(dock, fg_color="transparent")
mid.pack(side="left", padx=4, pady=8)

vol_row = ctk.CTkFrame(mid, fg_color="transparent")
vol_row.pack(anchor="w", pady=(2, 4))

ctk.CTkLabel(vol_row, text="🔊", font=("Segoe UI", 13), text_color=TEXT_DIM).pack(side="left", padx=(0, 6))

def on_volume(val):
    pygame.mixer.music.set_volume(val)
    vol_pct.configure(text=f"{int(val * 100)}%")
    save_config()

vol_slider = ctk.CTkSlider(vol_row, from_=0, to=1, width=190, height=14,
                           button_color=GREEN, button_hover_color=GREEN_HOVER,
                           progress_color=GREEN, fg_color=PANEL_2,
                           command=on_volume)
vol_slider.set(0.75)
vol_slider.pack(side="left")

vol_pct = ctk.CTkLabel(vol_row, text="75%", width=40,
                       font=("Consolas", 11, "bold"), text_color=TEXT)
vol_pct.pack(side="left", padx=6)

device_var = tk.StringVar(value=device_names[0])

def apply_device(*_):
    name = device_var.get()
    for idx, dname in get_output_devices():
        if dname == name:
            try:
                pygame.mixer.quit()
                pygame.mixer.init(devicename=dname)
                pygame.mixer.music.set_volume(vol_slider.get())
            except Exception as e:
                print("Не удалось сменить устройство:", e)
            break
    save_config()

device_menu = ctk.CTkOptionMenu(
    mid, values=device_names, variable=device_var, width=330, height=30,
    corner_radius=8, fg_color=PANEL_2, button_color=BTN,
    button_hover_color=BTN_HOVER, dropdown_fg_color=PANEL,
    dropdown_hover_color=BTN_HOVER, font=("Consolas", 10),
    dropdown_font=("Consolas", 10), command=lambda _: apply_device()
)
device_menu.pack(anchor="w")

right_dock = ctk.CTkFrame(dock, fg_color="transparent")
right_dock.pack(side="right", padx=16, pady=18)

global_play_btn = ctk.CTkButton(
    right_dock, text=f"ВКЛ [{scan_name(global_bindings['play'])}]",
    width=96, height=34, corner_radius=8, fg_color=PANEL_2,
    hover_color=BTN_HOVER, border_width=1, border_color=BORDER,
    text_color=ACCENT, font=("Consolas", 10, "bold"),
    command=lambda: start_bind("play", global_play_btn)
)
global_play_btn.pack(side="left", padx=4)

global_stop_btn = ctk.CTkButton(
    right_dock, text=f"ВЫКЛ [{scan_name(global_bindings['stop'])}]",
    width=96, height=34, corner_radius=8, fg_color=PANEL_2,
    hover_color=BTN_HOVER, border_width=1, border_color=BORDER,
    text_color=TEXT, font=("Consolas", 10, "bold"),
    command=lambda: start_bind("stop", global_stop_btn)
)
global_stop_btn.pack(side="left", padx=4)

def add_sound():
    paths = filedialog.askopenfilenames(
        filetypes=[("Audio", "*.mp3 *.wav *.ogg")]
    )
    for p in paths:
        sounds.append([os.path.basename(p), p, get_duration_str(p)])
    rebuild_list()
    save_config()

add_btn = ctk.CTkButton(
    right_dock, text="＋ Добавить звук", width=140, height=36, corner_radius=8,
    fg_color=BTN, hover_color=BTN_HOVER, border_width=1, border_color=BORDER,
    text_color=TEXT, font=("Segoe UI", 12, "bold"), command=add_sound
)
add_btn.pack(side="left", padx=(8, 0))

# ---------- Обработка клавиш для биндов (только глобальные) ----------
def on_key(event):
    global binding_mode
    if not binding_mode:
        return
    sc = user32.MapVirtualKeyW(event.keycode, 0)
    if sc == 0:
        return

    mode_type, action = binding_mode
    if mode_type == "global":
        global_bindings[action] = sc
        if action == "play":
            global_play_btn.configure(text=f"ВКЛ [{scan_name(sc)}]")
        else:
            global_stop_btn.configure(text=f"ВЫКЛ [{scan_name(sc)}]")

    binding_mode = None
    save_config()

root.bind_all("<KeyPress>", on_key)

# ---------- Анимация активной строки ----------
def animate_bars():
    global anim_step
    anim_step += 1
    if is_playing:
        rebuild_list()
    root.after(180, animate_bars)

# ---------- Стартовая инициализация ----------
load_config()

vol_slider.set(volume_value / 100)
vol_pct.configure(text=f"{volume_value}%")
pygame.mixer.music.set_volume(volume_value / 100)

if selected_device in device_names:
    device_var.set(selected_device)
elif cable_device:
    device_var.set(cable_device)
    selected_device = cable_device
else:
    device_var.set(device_names[0])

global_play_btn.configure(text=f"ВКЛ [{scan_name(global_bindings['play'])}]")
global_stop_btn.configure(text=f"ВЫКЛ [{scan_name(global_bindings['stop'])}]")

rebuild_list()
threading.Thread(target=hotkey_loop, daemon=True).start()
animate_bars()

if not first_run_done:
    root.after(350, show_guide)

root.mainloop()
