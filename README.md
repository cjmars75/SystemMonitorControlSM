# System Monitor Control SM v2.1.0 (macOS 14+ / Apple Silicon)

[English](#english) | [Українська](#українська)

---

<a name="english"></a>
## English

> **A comprehensive, non-commercial macOS Menu Bar utility for real-time system telemetry (CPU, GPU, RAM, internal/external SSD SMART, Network & Wi-Fi) and fail-safe SMC fan control — featuring modular graphical Menu Bar widgets, hardware safety watchdogs, frozen process termination, 17 languages (Auto macOS + manual override), and SHA-256 verified GitHub Releases updates.**  
> **Author:** Serhii Makarenko (Сергій Макаренко)  
> **Development Approach:** AI-assisted / vibe-coding development with manual refinement, real-hardware testing, and tuning by the author.  
> **Project Status:** Personal non-commercial software distributed completely free of charge (Freeware). No commercial purpose, no paid services, and no donations accepted.

### Screenshots

| Fan Control & Presets | CPU & Per-Core Telemetry | GPU & Metal Processes |
| :---: | :---: | :---: |
| ![Fan Control](./screenshots/01_fan_control.png) | ![CPU Monitor](./screenshots/02_cpu_monitor.png) | ![GPU Monitor](./screenshots/03_gpu_monitor.png) |

| RAM & Memory Pressure | SSD & NVMe SMART | Network & Wi-Fi Quality |
| :---: | :---: | :---: |
| ![RAM Monitor](./screenshots/04_ram_monitor.png) | ![SSD SMART](./screenshots/05_ssd_smart.png) | ![Network & Wi-Fi](./screenshots/06_network_wifi.png) |

---

### 1. System Architecture

```
+--------------------------------------------------------------------------------+
|             System Monitor Control SM (SwiftUI / AppKit Menu Bar App)          |
|  - 6 Modular Menu Bar Widgets: Fan/Temp, CPU, GPU, RAM, SSD, Network           |
|  - Auto macOS Language Detection + Manual Switcher across 17 Languages         |
|  - Frozen Process Highlighting, Hover Summary & Safe User Process Termination  |
|  - GitHub Releases Updater (cjmars75/SystemMonitorControlSM) + SHA-256 Check   |
|  - Settings Window: Curve Editor, 40+ Thermal Sensors, Zero-Trace Uninstaller  |
+---------------------------------------+----------------------------------------+
                                        |
                                        | UNIX Domain Socket (/var/run/smfancontrol.sock)
                                        v
+--------------------------------------------------------------------------------+
|       com.serhii.fancontrol.helper (Privileged LaunchDaemon / Root)            |
|  - Hardware Critical Override (90°C -> 100% RPM until cooled <75°C for 15s)    |
|  - Sensor Watchdog & Client Heartbeat Watchdog (auto-revert to Apple SMC Auto) |
|  - Safe Idle Floor & Hysteresis Smoothing Engine                               |
|  - Low-Level C/IOKit Hardware Backend: SMC.c & HIDThermal.c                    |
+--------------------------------------------------------------------------------+
```

---

### 2. Key Features

- **Modular Menu Bar Telemetry:**
  - **Fan & Temps:** Live RPM, peak SoC temperature, expert cooling presets (AI/LLM, Video Render, DAW/Audio, Silent Studio, macOS Native), manual RPM lock with timer, and 1-click Emergency Blast (100% RPM).
  - **CPU:** Total/User/System/Idle breakdown, Load Average, Uptime, individual P-core & E-core load bars, and top CPU processes.
  - **GPU:** Apple Silicon GPU core, Renderer, and Tiler utilization, active/allocated VRAM, Neural Engine (ANE) temperature, and active GPU/Metal processes.
  - **RAM:** Segmented memory bar (App, Wired, Compressed, Cached), Swap usage, Memory Pressure indicator, and top RAM consumers.
  - **SSD & SMART:** Real-time Read/Write sparklines, APFS & external volume capacities, and direct NVMe/PCIe/USB SMART telemetry (temperature, health %, wear %, spare %, media errors) with interactive drive inspection popovers.
  - **Network & Wi-Fi:** Live ↓/↑ bandwidth graphs, CoreWLAN Wi-Fi quality bar (RSSI, noise, SNR, Tx rate, channel, Wi-Fi standard), local/public IP with privacy mask, gateway/DNS, and active process sockets.
- **Interactive Process Control:**
  - Automatically detects frozen (`Not Responding` / `SSTOP` / `SZOMB`) processes, highlights them in red, displays a concise hover summary, and allows safe 1-click termination of user processes while strictly protecting macOS system daemons.
- **Multilingual Support (Auto macOS + 17 Languages):**
  - Automatically detects macOS system language (`Locale.preferredLanguages`) with smooth fallback to English (`en`), plus a manual override in the Menu Bar and Settings.
  - Supported languages: `uk`, `en`, `pl`, `cs`, `ro`, `de`, `fr`, `es`, `it`, `pt`, `hr`, `es-419`, `pt-BR`, `zh-Hans`, `ja`, `ko`, `hi`.
- **GitHub Releases Updater:**
  - Checks `cjmars75/SystemMonitorControlSM` via GitHub Releases API (manual + optional background check), verifies SHA-256 checksums, and safely updates both the `.app` and `LaunchDaemon`.

---

### 3. Installation & Zero-Trace Uninstallation

- **Via `.pkg` (Recommended):** Open `dist/SystemMonitorControlSM.pkg` to install `System Monitor Control SM.app` into `/Applications` and register `com.serhii.fancontrol.helper`.
- **Via `.dmg`:** Open `dist/SystemMonitorControlSM.dmg`, drag the app to `/Applications`, launch it, and activate the background daemon via Touch ID / password.
- **Zero-Trace Uninstall:**
  - **GUI:** Settings → **Zero-Trace Uninstall** → **Completely Uninstall System Monitor Control SM**.
  - **Terminal:**
    ```bash
    sudo ./Scripts/uninstall.sh
    ```

---

### 4. License & Non-Commercial Status

Distributed under the non-commercial copyright terms in [LICENSE.md](./LICENSE.md).  
This is a personal non-commercial project by **Serhii Makarenko**, provided completely free of charge — with no paid features, subscriptions, or donations.

---
---

<a name="українська"></a>
## Українська

> **Комплексна некомерційна утиліта для macOS Menu Bar, що об'єднує системний моніторинг у реальному часі (CPU, GPU, RAM, SMART внутрішніх і зовнішніх SSD, мережа та Wi-Fi) і безпечне керування охолодженням SMC — з модульними графічними віджетами, апаратними запобіжниками, керуванням завислими процесами, 17 мовами інтерфейсу (Авто macOS + ручний вибір) та оновлювачем через GitHub Releases із перевіркою SHA-256.**  
> **Автор:** Сергій Макаренко (Serhii Makarenko)  
> **Формат розробки:** AI-assisted / vibe-coding розробка з ручним доопрацюванням, тестуванням на реальному залізі Mac та тонким налаштуванням автором.  
> **Статус проєкту:** Особиста некомерційна розробка, що розповсюджується абсолютно безоплатно (Freeware). Без комерційної мети, платних послуг чи будь-яких донатів.

### Скріншоти інтерфейсу

| Керування кулером і пресети | Процесор (CPU) та ядра | Графіка (GPU) та Metal |
| :---: | :---: | :---: |
| ![Fan Control](./screenshots/01_fan_control.png) | ![CPU Monitor](./screenshots/02_cpu_monitor.png) | ![GPU Monitor](./screenshots/03_gpu_monitor.png) |

| Оперативна пам'ять (RAM) | Диски (SSD) та SMART | Мережа та якість Wi-Fi |
| :---: | :---: | :---: |
| ![RAM Monitor](./screenshots/04_ram_monitor.png) | ![SSD SMART](./screenshots/05_ssd_smart.png) | ![Network & Wi-Fi](./screenshots/06_network_wifi.png) |

---

### 1. Архітектурна схема компонентів

```
+--------------------------------------------------------------------------------+
|             System Monitor Control SM (SwiftUI / AppKit Menu Bar App)          |
|  - 6 модульних віджетів у Menu Bar: Fan/Temp, CPU, GPU, RAM, SSD, NET          |
|  - Автовизначення мови macOS + ручний вибір із 17 мов (незалежно від ОС)       |
|  - Підсвічування завислих процесів, коротка довідка та безпечне завершення     |
|  - Оновлювач через GitHub Releases (cjmars75/SystemMonitorControlSM) + SHA-256 |
|  - Вікно налаштувань: редактор кривих, 40+ термодатчиків, Zero-Trace деінстал. |
+---------------------------------------+----------------------------------------+
                                        |
                                        | UNIX Domain Socket (/var/run/smfancontrol.sock)
                                        v
+--------------------------------------------------------------------------------+
|       com.serhii.fancontrol.helper (Privileged LaunchDaemon / Root)            |
|  - Hardware Critical Override (90°C -> 100% RPM до охолодження <75°C / 15с)    |
|  - Sensor Watchdog & Client Heartbeat Watchdog (автоскидання в Apple SMC Auto) |
|  - Safe Idle Floor & Hysteresis Smoothing Engine                               |
|  - Низькорівневі C/IOKit модулі: SMC.c та HIDThermal.c                         |
+--------------------------------------------------------------------------------+
```

---

### 2. Основні можливості

- **Модульний моніторинг у Menu Bar:**
  - **Охолодження та температура:** поточні оберти RPM, пікова температура SoC, експертні пресети (AI/LLM, Video Render, DAW/Audio, Silent Studio, macOS Native), ручна фіксація RPM із таймером та кнопка екстреного продуву (100% RPM).
  - **CPU:** розбивка User/System/Idle, Load Average, Uptime, навантаження кожного P-core та E-core ядра і топ процесів.
  - **GPU:** завантаження ядра GPU, рендерера й тайлера, активна/виділена VRAM, температура Neural Engine (ANE) та активні Metal-процеси.
  - **RAM:** сегментована шкала (App, Wired, Compressed, Cached), обсяг Swap, тиск пам'яті та топ процесів за RAM.
  - **SSD & SMART:** графіки читання/запису в реальному часі, зайнятість томів APFS і зовнішніх дисків, а також точні SMART-показники внутрішніх і зовнішніх NVMe/PCIe/USB-накопичувачів (температура, здоров'я %, знос %, резерв, помилки) з інтерактивним спливаючим вікном діагностики.
  - **Мережа та Wi-Fi:** графіки швидкості ↓/↑, якість сигналу Wi-Fi через CoreWLAN (RSSI, шум, SNR, швидкість Tx, канал, стандарт), локальний і публічний IP із маскуванням, шлюз/DNS та активні мережеві порти.
- **Інтерактивна робота із завислими процесами:**
  - Автоматично виявляє процеси, що не відповідають (`Not Responding` / `SSTOP` / `SZOMB`), підсвічує їх червоним, показує коротку довідку при наведенні та дозволяє безпечно завершити користувацький процес в 1 клік, захищаючи системні процеси macOS.
- **Багатомовність (Авто macOS + 17 мов):**
  - Автоматичне визначення мови системи macOS (`Locale.preferredLanguages`) з фолбеком на англійську (`en`) та ручним перемикачем у Menu Bar і Налаштуваннях.
  - Підтримувані мови: `uk`, `en`, `pl`, `cs`, `ro`, `de`, `fr`, `es`, `it`, `pt`, `hr`, `es-419`, `pt-BR`, `zh-Hans`, `ja`, `ko`, `hi`.
- **Оновлення через GitHub Releases:**
  - Перевіряє релізи `cjmars75/SystemMonitorControlSM` через GitHub Releases API (вручну та опціонально у фоні), перевіряє контрольну суму SHA-256 та безпечно оновлює `.app` і `LaunchDaemon`.

---

### 3. Встановлення та деінсталяція без залишкових файлів

- **Через `.pkg` (рекомендовано):** запустіть `dist/SystemMonitorControlSM.pkg` для встановлення `System Monitor Control SM.app` у `/Applications` та автоматичної реєстрації `com.serhii.fancontrol.helper`.
- **Через `.dmg`:** відкрийте `dist/SystemMonitorControlSM.dmg`, перетягніть застосунок у `/Applications`, запустіть його та активуйте фоновий сервіс через Touch ID / пароль.
- **Zero-Trace деінсталяція:**
  - **Через інтерфейс:** Налаштування → **Деінсталяція** → **Повністю видалити утиліту з системи**.
  - **Через термінал:**
    ```bash
    sudo ./Scripts/uninstall.sh
    ```

---

### 4. Ліцензія та некомерційний статус

Проєкт розповсюджується за умовами некомерційної авторської ліцензії ([LICENSE.md](./LICENSE.md)).  
Це особиста некомерційна розробка **Сергія Макаренка**, що надається абсолютно безоплатно — без платних функцій, підписок чи донатів.

