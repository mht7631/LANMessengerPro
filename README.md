# LAN Messenger Pro v2 — فاز ۱: نام، ساختار، لایسنس، تنظیمات

## خلاصه

این فاز پروژه را از `softrose` به **LAN Messenger Pro** (پکیج `lanmsg`) تغییر نام می‌دهد، ساختار مخزن را استاندارد می‌کند و `config.py` را برای نسخهٔ ۲ بازنویسی می‌کند تا فیلدهای هویت دستگاه، سیاست اعتماد، سقف فایل و سیاست پاکسازی از همین حالا وجود داشته باشند. هیچ منطق شبکه‌ای در این فاز تغییر نمی‌کند؛ بعد از اعمال این فاز برنامه باید مثل قبل کار کند (با نام جدید).

**چه چیزهایی رفع می‌شود:** ایرادهای ۵.۴ (لایسنس)، ۵.۵ (ناهمخوانی نام)، ۵.۶ (README بدون بخش امنیت)، ۵.۷ (`.gitignore`، `pyproject.toml`، CHANGELOG، نسخه‌گذاری واحد)، ۶.۱ (`.title()` روی نام کاربری)، ۶.۵ (side effect در import)، ۶.۸ (ناهمخوانی صداها)، و ۲.۶ (تغییر بی‌صدای پورت؛ از طریق فیلد `tcp_port_locked`).

---

## ۱. دستورالعمل اعمال (در گیت‌هاب)

### ۱.۱ ساخت branch

در مخزن: **Branches → New branch → `v2`** از `main`.

### ۱.۲ تغییر نام پوشه و فایل‌ها

ویرایشگر وب گیت‌هاب امکان rename پوشه ندارد؛ یکی از دو راه:

**راه الف (پیشنهادی، روی رایانهٔ خودتان):**

```powershell
git clone https://github.com/mht7631/LANMessengerPro.git
cd LANMessengerPro
git checkout -b v2
git mv softrose lanmsg
git mv softrose.ico assets/lanmsg.ico
git rm --cached SoftRose.exe SoftRoseSetup.exe
git rm SoftRose.bat install.ps1 deploy.ps1 installer.py build.bat build_setup.bat setup.bat
```

سپس فایل‌های این سند را در مسیرهای گفته‌شده بسازید یا جایگزین کنید و:

```powershell
git add -A
git commit -m "v2 phase 1: rename to LAN Messenger Pro, license, config v2"
git push -u origin v2
```

**راه ب (فقط وب):** هر فایل داخل `softrose/` را باز کنید، در مسیر فایل نام پوشه را به `lanmsg` تغییر دهید و commit کنید (گیت‌هاب با تغییر مسیر، فایل را جابه‌جا می‌کند). برای فایل‌های باینری (`.wav`, `.ico`) باید دانلود و دوباره آپلود کنید.

### ۱.۳ جایگزینی سراسری نام‌ها (در فایل‌هایی که این فاز لمس نمی‌کند)

در `launcher.py`, `service.py`, `api.py`, `store.py`, `tray.py`, `net/*.py`, `web/js/*.js`, `web/css/app.css`: این‌ها در فازهای بعد کامل بازنویسی می‌شوند، ولی برای اینکه برنامه بین فازها اجرا شود، فعلاً این جایگزینی‌های متنی را انجام دهید (Find & Replace در VS Code، case-sensitive):

| پیدا کن | جایگزین کن |
|---|---|
| `from .config import` | بدون تغییر |
| `softrose.launcher` | `lanmsg.launcher` |
| `from softrose` | `from lanmsg` |
| `logging.getLogger("softrose")` | `logging.getLogger("lanmsg")` |
| `"softrose-notify"`, `"softrose-tray"` | `"lanmsg-notify"`, `"lanmsg-tray"` |
| `SOFTROSE_HOME` | `LANMSG_HOME` |
| `SOFTROSE_EDGE` | `LANMSG_EDGE` |
| `X-SoftRose-Token` | `X-LanMsg-Token` |
| `sr_token` | `lm_token` |
| `SoftRoseTrayIcon` | `LanMsgTrayIcon` |
| `"SoftRose"` (رشته‌های نمایشی) | `"LAN Messenger Pro"` |
| `softrose.log` | `lanmsg.log` |
| `RUN_VALUE = "SoftRose"` | `RUN_VALUE = "LANMessengerPro"` |
| `softrose.exe` | `LANMessengerPro.exe` |

`store.py` و `service.py` نام `softrose` را در SQL یا منطق استفاده نمی‌کنند؛ فقط docstring‌ها.

---

## ۲. ساختار نهایی مخزن (پس از فاز ۱)

```text
LANMessengerPro/
├─ .github/
│  └─ workflows/
│     └─ ci.yml                 (فاز ۶)
├─ assets/
│  └─ lanmsg.ico
├─ docs/
│  ├─ SECURITY.md
│  └─ UPGRADE-FROM-V1.md        (فاز ۶)
├─ lanmsg/
│  ├─ __init__.py
│  ├─ __main__.py
│  ├─ api.py
│  ├─ bus.py
│  ├─ config.py
│  ├─ identity.py               (فاز ۲)
│  ├─ launcher.py
│  ├─ service.py
│  ├─ store.py
│  ├─ tray.py
│  ├─ net/
│  │  ├─ __init__.py
│  │  ├─ core.py
│  │  ├─ discovery.py
│  │  ├─ proto.py
│  │  └─ tls.py                 (فاز ۲)
│  └─ web/
│     ├─ index.html
│     ├─ favicon.svg
│     ├─ css/app.css
│     ├─ js/app.js
│     ├─ js/i18n.js
│     └─ sounds/notify-1..5.wav
├─ scripts/
│  ├─ build.ps1                 (فاز ۶)
│  ├─ install.ps1               (فاز ۶)
│  └─ uninstall.ps1             (فاز ۶)
├─ tests/                       (فاز ۶)
├─ .gitignore
├─ CHANGELOG.md
├─ LICENSE
├─ README.md
├─ pyproject.toml
├─ requirements.txt
├─ requirements-dev.txt
└─ run.py
```

فایل‌های حذف‌شده از ریشه: `SoftRose.exe`, `SoftRoseSetup.exe` (باینری در گیت نگه نمی‌داریم؛ از Releases استفاده می‌شود), `SoftRose.bat`, `install.ps1`, `deploy.ps1`, `installer.py`, `build.bat`, `build_setup.bat`, `setup.bat` (در فاز ۶ با سه اسکریپت واحد جایگزین می‌شوند).

---

## ۳. فایل‌ها

### 3.1 `LICENSE`

```text
LAN Messenger Pro
Copyright (c) 2026 mht7631. All rights reserved.

PRIVATE AND PROPRIETARY SOFTWARE LICENSE

1. Grant. The copyright holder grants permission to use, run and modify
   this software only to the copyright holder and to individuals the
   copyright holder has explicitly authorised, on computers they control.

2. Restrictions. Except as stated in section 1, no person may copy,
   publish, distribute, sell, rent, sublicense, host as a service, or
   otherwise make this software or any derivative work available to any
   third party, in source or binary form, with or without modification.

3. No open-source grant. This software is not open source. Its presence
   in a publicly readable repository does not grant any licence beyond
   section 1. Forking on a code-hosting platform for the sole purpose of
   reading the code is tolerated; redistribution is not.

4. Trademarks. "LAN Messenger Pro" and the project logo may not be used
   to identify any other software.

5. No warranty. THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
   KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
   OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
   NONINFRINGEMENT. IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE FOR
   ANY CLAIM, DAMAGES OR OTHER LIABILITY ARISING FROM THE USE OF THE
   SOFTWARE.

6. Termination. Any breach of this licence terminates the permissions in
   section 1 automatically.
```

### 3.2 `.gitignore`

```text
# Python
__pycache__/
*.py[cod]
*.egg-info/
.venv/
venv/
.pytest_cache/
.mypy_cache/
.ruff_cache/

# Build output (binaries go to GitHub Releases, not git)
build/
build-setup/
dist/
*.exe
*.spec

# Local data and logs
*.log
*.db
*.db-journal
config.json
instance.json

# Editors / OS
.vscode/
.idea/
.DS_Store
Thumbs.db
```

### 3.3 `pyproject.toml`

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "lanmsg"
version = "2.0.0"
description = "LAN Messenger Pro: serverless, encrypted LAN/VLAN messenger for Windows"
readme = "README.md"
requires-python = ">=3.10"
license = {file = "LICENSE"}
authors = [{name = "mht7631"}]
classifiers = [
  "Private :: Do Not Upload",
  "Operating System :: Microsoft :: Windows",
  "Programming Language :: Python :: 3",
]
dependencies = [
  "cryptography>=43,<46",
]

[project.optional-dependencies]
build = ["pyinstaller>=6.11,<7"]
dev = [
  "pytest>=8",
  "pytest-asyncio>=0.24",
  "ruff>=0.6",
  "mypy>=1.11",
]

[project.scripts]
lanmsg = "lanmsg.launcher:main"

[tool.setuptools.packages.find]
include = ["lanmsg*"]

[tool.setuptools.package-data]
lanmsg = ["web/**/*", "web/sounds/*.wav"]

[tool.ruff]
line-length = 110
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "B", "UP", "S"]
ignore = ["S101", "S603", "S607", "E501"]

[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["tests"]

[tool.mypy]
python_version = "3.10"
ignore_missing_imports = true
check_untyped_defs = true
```

### 3.4 `requirements.txt`

```text
# Runtime dependency of LAN Messenger Pro v2.
# "cryptography" provides Ed25519 device identity, X.509 certificate
# generation and the TLS 1.3 transport. Everything else is stdlib.
cryptography>=43,<46
```

### 3.5 `requirements-dev.txt`

```text
-r requirements.txt
pyinstaller>=6.11,<7
pytest>=8
pytest-asyncio>=0.24
ruff>=0.6
mypy>=1.11
```

### 3.6 `run.py`

```python
"""Development entry point.

    python run.py                 start with the desktop window
    python run.py --headless      API + network only, no window
    python run.py --home DIR      use DIR instead of %APPDATA%\\LANMessengerPro

Installed builds use the frozen executable produced by scripts/build.ps1.
"""

from __future__ import annotations

import sys
from pathlib import Path

sys.path.insert(0, str(Path(__file__).resolve().parent))

from lanmsg.launcher import main  # noqa: E402

if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.7 `lanmsg/__init__.py`

```python
"""LAN Messenger Pro: serverless, encrypted messenger for a LAN or VLAN."""

from .config import APP_ID, APP_NAME, APP_VERSION, PROTOCOL_VERSION

__all__ = ["APP_ID", "APP_NAME", "APP_VERSION", "PROTOCOL_VERSION"]
```

### 3.8 `lanmsg/__main__.py`

```python
from __future__ import annotations

from .launcher import main

if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.9 `lanmsg/config.py`

بازنویسی کامل. تفاوت‌ها با نسخهٔ ۱:

- `APP_ID` (`lanmsg`) برای نام پوشه، لاگ، کلید رجیستری و متغیرهای محیطی؛ `APP_NAME` فقط برای نمایش.
- `PROTOCOL_VERSION = 2`.
- `data_dir()` دیگر در import پوشه نمی‌سازد؛ `ensure_dirs()` جدا است.
- `default_display_name()` فقط `.strip()` و حذف `.`/`_`، بدون `.title()`.
- `user_id` حذف شد؛ از فاز ۲ هویت از `identity.py` می‌آید (`device_id`). برای migration تاریخچه، `legacy_user_id` نگه داشته می‌شود.
- فیلدهای جدید: `trust_mode`, `max_file_mb`, `min_free_mb`, `history_days`, `tcp_port_locked`, `log_level`, `allow_exec_open`, `edit_window_min`.
- صداها به `1..5` پیوسته تغییر کردند؛ فایل `notify-6.wav` را به `notify-4.wav` تغییر نام دهید تا با README و UI یکی شود (`notify-5.wav` می‌ماند).
- اعتبارسنج `window` حداقل ۹۰۰×۶۰۰ را حفظ می‌کند ولی مقدار پیش‌فرض را به ۱۱۰۰×۷۲۰ می‌آورد تا روی ۱۳۶۶×۷۶۸ جا شود.

```python
"""Configuration, identifiers and filesystem locations for LAN Messenger Pro."""

from __future__ import annotations

import getpass
import json
import os
import threading
from pathlib import Path
from typing import Any, Callable, Dict

# ---------------------------------------------------------------- identifiers

APP_ID = "lanmsg"                       # folder, log, registry, env prefix
APP_NAME = "LAN Messenger Pro"          # what the user sees
APP_VERSION = "2.0.0"
PROTOCOL_VERSION = 2                    # v1 peers are rejected on purpose
BROADCAST_CONV = "broadcast"
ENV_HOME = "LANMSG_HOME"
ENV_EDGE = "LANMSG_EDGE"
EXE_NAME = "LANMessengerPro.exe"
RUN_VALUE = "LANMessengerPro"           # HKCU\...\Run value name

# ------------------------------------------------------------------ locations

def data_dir() -> Path:
    """Per-user data folder. Does not touch the filesystem; see ensure_dirs()."""
    override = os.environ.get(ENV_HOME)
    if override:
        return Path(override).expanduser()
    base = os.environ.get("APPDATA") or str(Path.home())
    return Path(base) / "LANMessengerPro"

def default_download_dir() -> Path:
    return Path.home() / "Downloads" / "LAN Messenger Pro"

def ensure_dirs() -> Path:
    """Create the data folder (and identity subfolder) once, at startup."""
    home = data_dir()
    (home / "identity").mkdir(parents=True, exist_ok=True)
    return home

def default_display_name() -> str:
    try:
        raw = getpass.getuser()
    except Exception:
        raw = "User"
    cleaned = (raw or "User").replace(".", " ").replace("_", " ").strip()
    return (cleaned or "User")[:32]

# ----------------------------------------------------------------- validators

def _as_bool(value: Any) -> bool:
    if isinstance(value, str):
        return value.strip().lower() in ("1", "true", "yes", "on")
    return bool(value)

def _as_text(value: Any) -> str:
    return str(value or "").strip()

def _as_multiline(value: Any) -> str:
    return str(value or "").strip()[:200]

def _as_channel(value: Any) -> str:
    text = "".join(ch for ch in str(value or "").strip() if ch.isprintable())[:48]
    return text or "default"

def _status(value: Any) -> str:
    text = str(value or "").lower()
    return text if text in ("online", "away", "busy", "invisible") else "online"

def _lang(value: Any) -> str:
    text = str(value or "").lower()
    return text if text in ("fa", "en") else "fa"

def _theme(value: Any) -> str:
    text = str(value or "").lower()
    return text if text in ("dark", "light", "system") else "system"

def _sound_choice(value: Any) -> str:
    text = str(value or "1").strip()
    return text if text in ("1", "2", "3", "4", "5") else "1"

def _port(fallback: int) -> Callable[[Any], int]:
    def check(value: Any) -> int:
        try:
            port = int(value)
        except (TypeError, ValueError):
            return fallback
        return port if 1024 <= port <= 65000 else fallback
    return check

def _trust_mode(value: Any) -> str:
    text = str(value or "").lower()
    return text if text in ("auto", "confirm", "strict") else "confirm"

def _log_level(value: Any) -> str:
    text = str(value or "").upper()
    return text if text in ("DEBUG", "INFO", "WARNING") else "INFO"

def _bounded_int(lo: int, hi: int, fallback: int) -> Callable[[Any], int]:
    def check(value: Any) -> int:
        try:
            number = int(value)
        except (TypeError, ValueError):
            return fallback
        return min(hi, max(lo, number))
    return check

def _window(value: Any) -> Dict[str, int]:
    if not isinstance(value, dict):
        return {"w": 1100, "h": 720}
    try:
        return {"w": max(900, int(value.get("w", 1100))), "h": max(600, int(value.get("h", 720)))}
    except (TypeError, ValueError):
        return {"w": 1100, "h": 720}

def _path_or_empty(value: Any) -> str:
    text = str(value or "").strip()
    return str(Path(text).expanduser()) if text else ""

# ------------------------------------------------------------------- defaults

DEFAULTS: Dict[str, Any] = {
    # profile
    "display_name": "",
    "status": "online",
    "status_message": "",
    "legacy_user_id": "",       # v1 user_id, kept only to link old history
    # network
    "channel": "default",
    "tcp_port": 45900,
    "tcp_port_locked": True,    # never silently move to another port
    "discovery_port": 45911,
    "multicast_group": "239.255.77.77",
    "discovery": True,
    # security
    "trust_mode": "confirm",    # auto | confirm | strict
    "max_file_mb": 2048,
    "min_free_mb": 500,
    "allow_exec_open": False,   # open .exe/.bat/... from the chat directly
    "edit_window_min": 60,      # minutes a sent message may still be edited
    # storage
    "download_dir": "",
    "history_days": 0,          # 0 = keep forever
    # ui
    "lang": "fa",
    "theme": "system",
    "notify": True,
    "sound": True,
    "notify_sound": "1",
    "hide_offline": False,
    "auto_accept_files": False,
    "start_with_windows": False,
    "window": {"w": 1100, "h": 720},
    "first_run": True,
    "log_level": "INFO",
}

VALIDATORS: Dict[str, Callable[[Any], Any]] = {
    "display_name": lambda v: _as_text(v)[:32],
    "status": _status,
    "status_message": _as_multiline,
    "legacy_user_id": lambda v: _as_text(v)[:64],
    "channel": _as_channel,
    "tcp_port": _port(45900),
    "tcp_port_locked": _as_bool,
    "discovery_port": _port(45911),
    "multicast_group": lambda v: _as_text(v) or "239.255.77.77",
    "discovery": _as_bool,
    "trust_mode": _trust_mode,
    "max_file_mb": _bounded_int(1, 65536, 2048),
    "min_free_mb": _bounded_int(50, 65536, 500),
    "allow_exec_open": _as_bool,
    "edit_window_min": _bounded_int(0, 1440, 60),
    "download_dir": _path_or_empty,
    "history_days": _bounded_int(0, 3650, 0),
    "lang": _lang,
    "theme": _theme,
    "notify": _as_bool,
    "sound": _as_bool,
    "notify_sound": _sound_choice,
    "hide_offline": _as_bool,
    "auto_accept_files": _as_bool,
    "start_with_windows": _as_bool,
    "window": _window,
    "first_run": _as_bool,
    "log_level": _log_level,
}

# Keys the browser UI may change through PATCH /api/settings.
UI_WRITABLE = frozenset(DEFAULTS) - {"legacy_user_id", "first_run"}

# ---------------------------------------------------------------------- config

class Config:
    """Thread-safe JSON configuration with validation and v1 migration."""

    def __init__(self, path: Path | None = None) -> None:
        self.path = Path(path) if path else data_dir() / "config.json"
        self._lock = threading.RLock()
        self.data: Dict[str, Any] = dict(DEFAULTS)
        self.load()

    # -- load / save

    def load(self) -> None:
        raw: Dict[str, Any] = {}
        try:
            parsed = json.loads(self.path.read_text(encoding="utf-8"))
            if isinstance(parsed, dict):
                raw = parsed
        except FileNotFoundError:
            raw = {}
        except Exception:
            try:
                self.path.replace(self.path.with_suffix(".broken.json"))
            except OSError:
                pass
        self._migrate_v1(raw)
        for key, value in raw.items():
            if key in DEFAULTS:
                try:
                    self.data[key] = VALIDATORS[key](value)
                except Exception:
                    continue
        if not self.data.get("display_name"):
            self.data["display_name"] = default_display_name()
        if not self.data.get("download_dir"):
            self.data["download_dir"] = str(default_download_dir())
        try:
            os.makedirs(self.data["download_dir"], exist_ok=True)
        except OSError:
            self.data["download_dir"] = str(default_download_dir())
            os.makedirs(self.data["download_dir"], exist_ok=True)
        self.save()

    @staticmethod
    def _migrate_v1(raw: Dict[str, Any]) -> None:
        """Map v1 (SoftRose) keys onto v2 names in place."""
        if "user_id" in raw and not raw.get("legacy_user_id"):
            raw["legacy_user_id"] = raw.pop("user_id")
        # v1 sound ids 1,2,3,5,6  ->  v2 ids 1,2,3,4,5
        sound = str(raw.get("notify_sound", "1"))
        raw["notify_sound"] = {"5": "4", "6": "5"}.get(sound, sound)
        # v1 hid offline peers by default; v2 shows them (greyed) so history stays reachable
        raw.pop("org", None)

    def save(self) -> None:
        with self._lock:
            self.path.parent.mkdir(parents=True, exist_ok=True)
            payload = json.dumps(self.data, ensure_ascii=False, indent=2)
            tmp = self.path.with_name(self.path.name + ".tmp")
            tmp.write_text(payload, encoding="utf-8")
            os.replace(tmp, self.path)

    # -- access

    def get(self, key: str, fallback: Any = None) -> Any:
        with self._lock:
            return self.data.get(key, fallback)

    def set(self, key: str, value: Any) -> Any:
        with self._lock:
            if key not in DEFAULTS:
                raise KeyError(key)
            self.data[key] = VALIDATORS[key](value)
            return self.data[key]

    def update(self, patch: Dict[str, Any], *, from_ui: bool = False) -> Dict[str, Any]:
        with self._lock:
            for key, value in patch.items():
                if key not in DEFAULTS:
                    continue
                if from_ui and key not in UI_WRITABLE:
                    continue
                try:
                    self.data[key] = VALIDATORS[key](value)
                except Exception:
                    continue
            self.save()
            return dict(self.data)

    def snapshot(self) -> Dict[str, Any]:
        with self._lock:
            return dict(self.data)

    # -- derived

    def max_file_bytes(self) -> int:
        return int(self.get("max_file_mb")) * 1024 * 1024

    def min_free_bytes(self) -> int:
        return int(self.get("min_free_mb")) * 1024 * 1024

    def profile(self, device_id: str) -> Dict[str, Any]:
        """Wire profile. The id is the cryptographic device id (phase 2)."""
        with self._lock:
            return {
                "id": device_id,
                "name": self.data["display_name"],
                "status": self.data["status"],
                "message": self.data["status_message"],
            }
```

نکتهٔ اتصال: در نسخهٔ فعلی `cfg.profile()` بدون آرگومان صدا زده می‌شود (`service.py`, `core.py`). تا فاز ۲ که `identity.py` می‌آید، در `service.py` به‌طور موقت `self.cfg.profile(self.cfg.get("legacy_user_id") or uuid.uuid4().hex)` بگذارید؛ در فاز ۲ این خط با `self.identity.device_id` جایگزین می‌شود.

### 3.10 `CHANGELOG.md`

```markdown
# Changelog

All notable changes to LAN Messenger Pro are recorded here.

## [2.0.0] - unreleased

### Changed
- Renamed from "SoftRose Messenger" to "LAN Messenger Pro"; package `softrose` -> `lanmsg`.
- Data folder moved to `%APPDATA%\LANMessengerPro` (v1 settings are migrated on first run).
- Protocol version 2. v1 peers are not accepted.
- Notification sounds renumbered 1-5.
- TCP port no longer changes silently when busy; the app reports the conflict instead.
- Display name no longer title-cases the Windows username.

### Added
- LICENSE (private, proprietary).
- `pyproject.toml`, `.gitignore`, `CHANGELOG.md`, `docs/SECURITY.md`.
- Settings: trust mode, max file size, minimum free disk, executable-open guard,
  edit time window, history retention, log level.

### Security
- (phase 2) Ed25519 device identity, per-device X.509 certificate, TLS 1.3 transport.
- (phase 3) Signed, replay-protected discovery packets.
- (phase 4) File size cap, free-space check, SHA-256 verification, executable guard;
  API token moved out of the URL, CSRF protection, Origin/Host checks.

## [1.0.0] - 2026-12-05
- Initial upload as SoftRose Messenger.
```

### 3.11 `docs/SECURITY.md`

```markdown
# Security model

LAN Messenger Pro v2 is designed for a small, trusted group on one LAN/VLAN.
This page states what it protects against and what it does not.

## What v2 protects

| Threat | Protection |
|---|---|
| Reading messages/files on the wire | TLS 1.3 on every TCP connection |
| Impersonating another user | Ed25519 device identity bound to the TLS certificate; a name without the matching key is rejected |
| Fake discovery packets | Every UDP announce is signed; stale or replayed packets are dropped |
| Account takeover via rename/adopt | Peers are keyed by certificate fingerprint, not by host/port |
| Disk-fill via file offers | Size cap (default 2 GB) and free-space check before accepting |
| Corrupted or truncated files | SHA-256 verified before the file is moved out of `.partial` |
| Running a received executable by accident | Executable types are not opened from the chat unless enabled in settings |
| Local processes hijacking the UI API | Token is never in the URL; HttpOnly cookie, Origin/Host checks, CSRF token |

## What v2 does not protect

- Someone with physical or admin access to your Windows account can read the
  local database and private key.
- A device you already trusted can misbehave; revoke it from Settings -> Devices.
- Discovery packets reveal that the app is running and the display name.
- There is no end-to-end encryption for the "send to everyone" broadcast beyond
  the per-peer TLS sessions it is fanned out over.

## Trust modes

- **auto**: trust every new device on first contact (home use only).
- **confirm** (default): new devices appear with a "new device" badge and must be
  accepted once.
- **strict**: additionally compare the 6-word verification code shown on both
  screens before accepting.

If a known device shows up with a different fingerprint, it is blocked until you
explicitly re-accept it, regardless of mode.

## Reporting

This is a private project. Report issues to the repository owner directly.
```

### 3.12 `README.md`

```markdown
# LAN Messenger Pro

پیام‌رسان سبک، بدون سرور و **رمزنگاری‌شده** برای شبکه‌های محلی و VLAN. الهام‌گرفته از ایدهٔ پیام‌رسان‌های LAN سازمانی، ولی نوشته‌شده از صفر برای استفادهٔ خصوصی: بدون سرور، بدون حساب کاربری، بدون اینترنت.

> نسخهٔ ۲ با نسخهٔ ۱ (SoftRose Messenger) سازگار نیست. همهٔ دستگاه‌ها باید هم‌زمان به نسخهٔ ۲ بروند. تنظیمات و تاریخچهٔ پیام‌ها خودکار منتقل می‌شوند.

---

## چطور کار می‌کند

1. **کشف خودکار:** هر دستگاه هر چند ثانیه یک بستهٔ UDP امضاشده به multicast `239.255.77.77` و broadcast روی پورت `45911` می‌فرستد.
2. **ارتباط مستقیم و رمزشده:** پیام‌ها و فایل‌ها روی TCP پورت `45900` با **TLS 1.3** منتقل می‌شوند.
3. **هویت دستگاه:** هر نصب یک کلید Ed25519 منحصربه‌فرد دارد. نام نمایشی قابل تغییر است، ولی هویت از کلید می‌آید و قابل جعل نیست.

نه سرور لازم است، نه لیست IP. دو دستگاه در یک VLAN که multicast/broadcast بینشان باز باشد، همدیگر را می‌بینند.

---

## ویژگی‌ها

- کشف خودکار همکاران روی LAN/VLAN
- گفت‌وگوی دو نفره و اعلان گروهی (ارسال به همه)
- ارسال فایل و **کل پوشه** با Drag & Drop، پذیرش/رد، نمایش پیشرفت، تأیید SHA-256
- سقف اندازهٔ فایل و بررسی فضای دیسک قبل از پذیرش
- وضعیت آنلاین/غایب/مشغول/نامرئی، پیام وضعیت، «در حال تایپ»، تیک تحویل و خوانده‌شدن
- ویرایش پیام (تا ۶۰ دقیقه، قابل تنظیم) با نگه‌داری نسخهٔ قبلی
- ایموجی دسته‌بندی‌شده، جست‌وجو در گفت‌وگوها و پیام‌ها
- صف آفلاین تا ۳ روز
- اعلان رومیزی و ۵ صدای قابل انتخاب
- **دستگاه‌های مورد اعتماد:** تأیید دستگاه جدید، نمایش fingerprint، هشدار تغییر هویت، لغو اعتماد
- رابط فارسی راست‌به‌چپ و انگلیسی، پوستهٔ تیره/روشن/سیستم
- اجرا در سینی سیستم، اجرای خودکار با ویندوز

---

## پیش‌نیازها

| مورد | حداقل |
|---|---|
| ویندوز | ۱۰ (نسخهٔ 1903+) یا ۱۱ |
| مرورگر | Microsoft Edge (همراه ویندوز) |
| برای ساخت از سورس | Python 3.10+ و `pip install -r requirements-dev.txt` |

نسخهٔ نصب‌شده (EXE) به Python نیاز ندارد.

---

## نصب

از صفحهٔ **Releases** مخزن، `LANMessengerPro-Setup.exe` را دانلود و اجرا کنید. نصب‌کننده:

- برنامه را در `%LOCALAPPDATA%\Programs\LANMessengerPro` نصب می‌کند (بدون نیاز به Administrator).
- میان‌بر دسکتاپ و منوی Start می‌سازد.
- در صورت تأیید شما، یک قانون فایروال فقط برای `LANMessengerPro.exe`، فقط پروفایل‌های Private و Domain می‌سازد.
- با `LANMessengerPro-Setup.exe --uninstall` حذف می‌شود؛ پیام‌ها و کلید دستگاه باقی می‌مانند.

### اجرا از سورس (توسعه)

```powershell
git clone https://github.com/mht7631/LANMessengerPro.git
cd LANMessengerPro
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
python run.py
```

### ساخت EXE

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

خروجی: `dist\LANMessengerPro\` (پوشه‌ای، سریع‌تر و سازگارتر با آنتی‌ویروس) و `dist\LANMessengerPro-Setup.exe`.

---

## اولین اجرا و اعتماد به دستگاه‌ها

بار اول، برنامه یک **کلید دستگاه** می‌سازد و در `%APPDATA%\LANMessengerPro\identity\` نگه می‌دارد. این کلید را کپی یا به اشتراک نگذارید.

وقتی دستگاه جدیدی در شبکه ظاهر می‌شود:

- در حالت **تأیید** (پیش‌فرض): با نشان «دستگاه جدید» دیده می‌شود؛ یک بار «پذیرش» را بزنید.
- در حالت **سخت‌گیرانه**: علاوه بر پذیرش، کد ۶ کلمه‌ای روی دو صفحه باید یکسان باشد.
- در حالت **خودکار**: بدون تأیید پذیرفته می‌شود (فقط برای شبکهٔ خانگی).

اگر دستگاهی که قبلاً پذیرفته شده با کلید دیگری برگردد (نصب مجدد ویندوز یا جعل)، تا تأیید دوبارهٔ شما مسدود می‌ماند.

---

## استفاده

- **گفت‌وگو:** روی نام همکار کلیک کنید.
- **ارسال به همه:** گفت‌وگوی «همه» را انتخاب کنید.
- **فایل/پوشه:** گیرهٔ کاغذ یا Drag & Drop. فایل‌ها در `Downloads\LAN Messenger Pro\<فرستنده>\<تاریخ_ساعت>\` ذخیره می‌شوند.
- **فایل اجرایی دریافتی:** برنامه آن را ذخیره می‌کند ولی مستقیم باز نمی‌کند، مگر در تنظیمات اجازه دهید.
- **ویرایش پیام:** تا ۶۰ دقیقه بعد از ارسال؛ متن قبلی با کلیک روی «ویرایش‌شده» دیده می‌شود.
- **سینی سیستم:** بستن پنجره برنامه را نمی‌بندد؛ راست‌کلیک روی آیکون → خروج.

کلیدها: `/` جست‌وجو، `Enter` ارسال، `Shift+Enter` خط جدید، `Esc` بستن.

---

## شبکه

| تنظیم | پیش‌فرض | توضیح |
|---|---|---|
| کانال | `default` | فقط دستگاه‌های هم‌کانال همدیگر را می‌بینند. **کانال رمز نیست**؛ امنیت از کلید دستگاه و TLS می‌آید. |
| پورت TCP | `45900` | پیام و فایل (TLS). اگر اشغال باشد برنامه خطا می‌دهد؛ پورت را خودکار عوض نمی‌کند. |
| پورت کشف | `45911` | UDP multicast/broadcast |
| گروه multicast | `239.255.77.77` | |

برنامه فقط روی رابط‌های شبکهٔ محلی (Private/Domain) گوش می‌دهد و رابط‌های VPN و Public را نادیده می‌گیرد.

نکات VLAN: همهٔ دستگاه‌ها در یک subnet؛ AP Isolation خاموش؛ IGMP Snooping باید گروه multicast را عبور دهد.

---

## داده‌ها

```text
%APPDATA%\LANMessengerPro\
├─ config.json          تنظیمات
├─ messages.db          تاریخچه و دستگاه‌های مورد اعتماد (SQLite)
├─ identity\
│  ├─ device-key.pem    کلید خصوصی دستگاه (فقط همین کاربر ویندوز)
│  └─ device-cert.pem   گواهی عمومی
├─ lanmsg.log           گزارش
└─ browser\             پروفایل Edge پنجرهٔ برنامه
```

برای پشتیبان‌گیری کل پوشه را کپی کنید. اگر `identity\` را به دستگاه دیگری ببرید، آن دستگاه «همین دستگاه» شناخته می‌شود؛ معمولاً نمی‌خواهید.

---

## امنیت

خلاصه در [docs/SECURITY.md](docs/SECURITY.md). به‌طور خلاصه: ترافیک رمز است، هویت‌ها قابل جعل نیستند، ولی هر کسی که به حساب ویندوز شما دسترسی دارد به پیام‌ها هم دسترسی دارد.

---

## عیب‌یابی

**همکاران دیده نمی‌شوند:** کانال یکسان؟ فایروال `LANMessengerPro.exe` را مجاز کرده؟ VPN خاموش؟ هر دو نسخهٔ ۲؟ در تنظیمات → شبکه، رابط‌های فعال را ببینید.

**دستگاه «مسدود» نشان داده می‌شود:** fingerprint تغییر کرده. اگر طرف مقابل واقعاً ویندوز را دوباره نصب کرده، از تنظیمات → دستگاه‌ها دوباره بپذیرید.

**پورت ۴۵۹۰۰ اشغال است:** پورت دیگری در تنظیمات انتخاب کنید و روی همهٔ دستگاه‌ها یکی کنید.

**لاگ:** `%APPDATA%\LANMessengerPro\lanmsg.log`؛ برای جزئیات بیشتر `log_level` را در تنظیمات روی `DEBUG` بگذارید.

---

## لایسنس

خصوصی و اختصاصی. بازتوزیع ممنوع. متن کامل در [LICENSE](LICENSE).
