<div align="center">

# GTA6-KytyPS5-GTA-6

### Форк KytyPS5, созданный ради одной цели: комфортной игры в Grand Theft Auto VI на ПК.


<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux-experimental-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Vulkan-1.3-AC162C?logo=vulkan&logoColor=white" alt="Vulkan">
  <img src="https://img.shields.io/badge/C%2B%2B-20-00599C?logo=cplusplus&logoColor=white" alt="C++">
</p>

<img width="500" height="281" alt="gta6" src="https://github.com/user-attachments/assets/646dee97-d125-470c-8db1-fb5665dabac5" />


</div>


<img width="1672" height="941" alt="GTA6-KYTY" src="https://github.com/user-attachments/assets/1b8e280d-3fc5-4465-80df-3419be4fc6ea" />


<img width="2560" height="1440" alt="GTA6-SCREEN" src="https://github.com/user-attachments/assets/71e6fbd7-1add-4383-aa7c-d186846fdf69" />





## 💻 System requirements


| | Minimum | Recommended |
|---|---|---|
| **OS** | Windows 10 64-bit (22H2) | Windows 11 64-bit |
| **CPU** | 6 cores, AVX2 | 8+ cores, high single-thread performance |
| **GPU** | Vulkan 1.3 capable, 8 GB VRAM | 12 GB+ VRAM, recent NVIDIA / AMD |
| **RAM** | 16 GB | 32 GB |
| **Storage** | SSD, 300 GB free | NVMe SSD, 300 GB free |
| **Drivers** | Latest GPU driver | Latest GPU driver |

> [!TIP]
> SSD здесь принципиально важен: игра постоянно подгружает большие объёмы данных, а файлы кэша шейдеров
> непрерывно записываются в течение первых часов игры.

## Quick start

1. **Скачайте** последний архив `KytyPS5-GTA-6-vX.Y.Z-win64.zip` со страницы [Releases](../../releases/latest).
2. **Распакуйте** его в папку с коротким путём без спецсимволов, например `C:\Emulators\KytyPS5-GTA-6`.
3. **Обновите драйвер видеокарты** (требуется Vulkan 1.3).
4. **Запустите** `KytyPS5.exe`.

Первый запуск идёт медленнее, поскольку шейдеры компилируются и кэшируются. При последующих запусках
всё происходит быстрее и заметно плавнее.


## 🎮 Controls

| Action | Keyboard | Controller |
|---|---|---|
| Toggle overlay | `F1` | `Back + Y` |
| Screenshot | `F12` | `Back + X` |
| Pause emulation | `F5` | `Back + Start` |
| Toggle fullscreen | `Alt + Enter` | — |
| Reload shader cache | `Ctrl + R` | — |
| Quit | `Alt + F4` | `Back + Start (hold)` |

## Troubleshooting

<details>
<summary><b>The game does not start / crashes immediately</b></summary>

- Убедитесь, что драйвер GPU актуален и поддерживает Vulkan 1.3.
- Проверьте, что папка игры полная и имеет поддерживаемую структуру.
- Удалите папку `cache/` и попробуйте снова.
- Запустите с `log_level = "debug"` и приложите `logs/latest.log` к issue.

</details>

<details>
<summary><b>Heavy stuttering</b></summary>

- Первые часы — самые медленные: кэш шейдеров ещё только собирается.
- Включите `async_compile` и убедитесь, что кэш расположен на SSD.
- Закройте оверлеи другого ПО (запись, RGB, мониторинг).
- Попробуйте пресет **Performance**.

</details>

<details>
<summary><b>Black screen or missing graphics</b></summary>

- Если у вас несколько GPU, переключите устройство Vulkan в настройках.
- Отключите сторонние слои Vulkan (некоторые оверлеи их внедряют).
- Приложите лог и модель GPU к issue.

</details>

<details>
<summary><b>No sound or crackling audio</b></summary>

- Увеличьте `latency_ms` в секции аудио (попробуйте 120).
- Убедитесь, что устройство воспроизведения Windows по умолчанию не занято другим приложением в эксклюзивном режиме.

</details>

<details>
<summary><b>Controller is not detected</b></summary>

- Переподключите геймпад до запуска эмулятора.
- Для DualSense используйте USB или поддерживаемое Bluetooth-соединение и выберите профиль `dualsense`.


<details>
<summary><b>Will other PS5 games work?</b></summary>

Возможно, так как форк построен на том же ядре, но активно тестируется только GTA 6.

</details>

<details>
<summary><b>Is there a Linux or macOS build?</b></summary>

Основная целевая платформа — Windows. Linux находится в экспериментальном состоянии, macOS пока не поддерживается.

</details>


## Architecture

<!-- SAMPLE: replace with your real module layout -->

```mermaid
flowchart LR
    G[Guest game code] --> CPU[CPU / x86-64 execution layer]
    CPU --> SYS[Kernel & syscall emulation]
    CPU --> GFX[GPU command processor]
    GFX --> SH[Shader translator + cache]
    SH --> VK[Vulkan renderer]
    SYS --> AUD[Audio backend]
    SYS --> INP[Input: XInput / DualSense]
    VK --> OVL[Overlay & frame pacing]
```

| Module | Responsibility |
|---|---|
| `core/` | Guest memory, CPU execution, syscalls |
| `gpu/` | GPU command stream, shader translation, shader cache |
| `render/` | Vulkan backend, upscaling, frame pacing |
| `audio/` | Audio output and latency handling |
| `input/` | Keyboard, XInput, DualSense |
| `launcher/` | Library, presets, bug reporter |

## Roadmap

- [x] Fork setup and CI builds
- [x] GTA 6 game profile and presets
- [x] Persistent shader cache
- [x] Performance overlay
- [ ] Stable boot to main menu on all tested GPUs
- [ ] Stable in-game performance on mid-range hardware
- [ ] Remove remaining graphical artefacts
- [ ] Audio sync in cutscenes
- [ ] Controller polish (DualSense features)
- [ ] Linux parity
- [ ] Send generic fixes upstream

Подробности смотрите в [issue tracker](../../issues) и [project board](../../projects).

## Contributing

Мы рады любым вкладам.

1. Форкните репозиторий и создайте ветку: `git checkout -b feature/my-change`
2. Универсальные исправления эмулятора держите в **отдельных коммитах** от изменений, специфичных для GTA 6.
3. Добавляйте или обновляйте тесты там, где это имеет смысл.
4. Откройте pull request с описанием **что** изменилось и **как вы это проверили**.

Пожалуйста, прочитайте [CONTRIBUTING.md](CONTRIBUTING.md) и следуйте [Code of Conduct](CODE_OF_CONDUCT.md).
Для крупных изменений сначала откройте issue.

## Reporting issues

Используйте шаблоны issue и приложите:

- версию сборки или хеш коммита,
- версию игры,
- CPU, GPU и версию драйвера,
- версию ОС,
- ваши настройки (`config/`),
- `logs/latest.log`,
- шаги воспроизведения, а также скриншот или короткое видео, если это уместно.

Кнопка **Create bug report** в лаунчере автоматически собирает большую часть этих данных.

> [!IMPORTANT]
> Не публикуйте ссылки на игровые файлы, ключи или прошивки в issue и обсуждениях. Такие сообщения будут удалены.

## Credits

- **[InoriRus](https://github.com/InoriRus/Kyty)** — оригинальный эмулятор Kyty
- **[KytyPS5 contributors](https://github.com/KytyPS5/KytyPS5)** — эмулятор PS5, на котором основан этот форк
- Все, кто тестирует сборки и пишет подробные отчёты
- [FFmpeg](https://ffmpeg.org/), [Vulkan](https://www.vulkan.org/), [Qt](https://www.qt.io/) и другие открытые проекты, используемые в форке

---

**Если проект вам помогает, поставьте ему ⭐**

</div>