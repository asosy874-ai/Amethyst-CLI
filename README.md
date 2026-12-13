# Amethyst-CLI
Lightweight terminal music player written in Python. Features high-resolution cover art via Kitty Graphics Protocol, real-time synced lyrics, MPRIS desktop integration, and automatic playlist import.

Version: 0.9.0-rc2 (pre-release).

Quick Install & Testing

1. Clone the repository:
```
git clone https://github.com/asosy874-ai/Amethyst-CLI/
cd Amethyst-CLI
```
2. Run the automated installer (sets up an isolated .venv and links Amethyst to ~/.local/bin):
```
chmod +x install.sh
./install.sh
```
3. Launch from anywhere:
```
Amethyst
```

Audio visualizer in the player view: `cava` is a system dependency (found in PATH). Install it with your package manager (Linux/macOS/FreeBSD) or the official Windows x64 installer from https://github.com/karlstav/cava/releases; on other architectures build cava from source. Bars are smoothed between frames and tinted with the dominant color of the current cover art. Without `cava`, Windows uses WASAPI loopback via `soundcard` + `numpy` (installed automatically from `requirements.txt`); if that is unavailable too, a lightweight demo mode is used.

## Windows

Поддерживается (Windows 10+). Рекомендуется Windows Terminal или другой терминал с поддержкой ANSI/VT.

1. Установить Python 3.10+ (https://www.python.org/downloads/, поставить «Add Python to PATH»).
2. Установить mpv: https://mpv.io/installation/ — `mpv.exe` должен быть в PATH.
3. В папке проекта:
   ```
   py -m pip install -r requirements.txt
   py amethyst.py
   ```
4. Вход через cookie браузера работает для Chrome/Edge/Brave/Vivaldi/Opera/Firefox (расшифровку cookie делает yt-dlp).

Данные и авторизация хранятся в `%APPDATA%\amethyst`.
