<p align="center">
  <img src="build/icon.png" width="120" alt="Kinetika">
</p>

<h1 align="center">Kinetika</h1>

<p align="center">
  <b>3D song lyrics for Spotify, right on top of your Windows screen.</b><br>
  <sub><a href="#english">English</a> · <a href="#русский">Русский</a></sub>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Download" src="https://img.shields.io/badge/Download-Windows%2010%2F11-1ed760?style=for-the-badge&logo=windows&logoColor=white"></a>
  <img alt="Freeware" src="https://img.shields.io/badge/License-Freeware-263241?style=for-the-badge">
  <a href="https://t.me/repos_github"><img alt="Telegram" src="https://img.shields.io/badge/Author-t.me%2Frepos__github-229ED9?style=for-the-badge&logo=telegram&logoColor=white"></a>
</p>

![Kinetika — 3D lyrics on your screen](docs/images/about.png)

---

## English

Kinetika shows the lyrics of whatever is playing in Spotify as **3D letters that fly in and
assemble word by word, exactly when they are sung** — in different places on your screen.
The text colour adapts live to whatever is behind it, so it stays readable on any wallpaper,
game or window. A small **notch** at the top of the screen opens on hover into a full control
panel.

### Features

- **Kinetic 3D lyrics** — words assemble letter by letter in time with the song, short phrases pop up in new spots.
- **Always readable** — ink colour is picked for contrast against the real background, in the cover's hues.
- **Feels the voice** — words follow the singer's pace, and a held scream turns the word red-hot: it trembles and boils, then cools down.
- **Hears the words** — optional local speech recognition (Whisper) finds when each word is really sung; the song is learned as it plays and is exact on every next listen.
- **Control notch** — seek, play/pause, next/previous, shuffle, repeat, Spotify volume, ♥ save to Liked Songs, lyrics on/off.
- **A spinning record** — on every song change a big record with the song's cover flies in above the title and spins.
- **Every language** — lyrics in 41 writing systems: Chinese, Japanese, Korean, Arabic and Hebrew (right to left), Hindi and other Indian scripts, Thai, Greek, Vietnamese and more, each in a proper Windows font.
- **Music right in the panel** — live search with covers, your playlists by link, Liked Songs and recent tracks. Click a song — it plays, without bringing the Spotify window up.
- **8 fonts with Cyrillic**, text size and lyrics timing in the tray menu.
- **No login, no API keys.** Works with a free Spotify account.

![Controls](docs/images/controls.png)

![Search and play](docs/images/search.png)

### Install

![Install](docs/images/install.png)

1. Download **`Kinetika-Setup-x.y.z.exe`** from [Releases](../../releases/latest).
2. If Windows shows *“Windows protected your PC”*, click **More info → Run anyway** (the installer isn’t code-signed).
3. Install — no admin rights needed. Shortcuts appear on the desktop and in Start.
4. Play music in Spotify. Hover the tab at the top of the screen.

No install? Use **`Kinetika-Portable-x.y.z.exe`** (starts slower — it unpacks itself each time).
Updating: just run the new Setup over the old version — settings and learned songs are kept.

**Requirements:** Windows 10 (1809+) or 11, 64-bit · Spotify desktop app (free works) · internet for lyrics.

### How to use

1. **Start Spotify** and play any song. The lyrics appear on your screen as 3D words; the first seconds of a
   song may show its title while the lyrics load.
2. **Hover the small tab** at the top of the screen — the control notch slides out: seek bar, play/pause,
   previous/next, shuffle, repeat, volume (hover the speaker icon), **T** to hide/show the lyrics.
3. **Find music without leaving your window:** the list icon on the right opens search, your playlists
   (paste a Spotify playlist link) and recent tracks. Click a song — it starts playing; Spotify stays hidden.
4. **Exact timing by voice (optional):** right-click the Kinetika tray icon → **Exact timing by voice
   (Whisper)**. The first time it downloads the speech model (181 MB). From then on Kinetika listens to the
   singing and lines the words up with it; every song gets exact after you've heard it once.
5. **Make it yours** in the tray menu: font, text size, lyrics timing (earlier/later), start with Windows.

![Settings in the tray menu](docs/images/settings-en.png)

### Shortcuts

| | |
|---|---|
| Open the panel | hover the tab at the top of the screen |
| Lyrics on / off | **T** button or `Ctrl` + `Alt` + `T` |
| Hide the notch | `Ctrl` + `Alt` + `L` or click the tray icon |
| Font, size, timing, autostart, Whisper | right-click the tray icon |

### Troubleshooting

- **No lyrics:** the song may have no synced lyrics on LRCLIB — Kinetika then shows the title only.
- **Lyrics a bit early or late:** switch on *Exact timing by voice*, or nudge it in the tray: *Lyrics timing*.
- **A song doesn't start from search:** keep the Spotify desktop app open (it may be minimised).
- **Windows SmartScreen warning:** *More info → Run anyway* — the installer isn't code-signed.

### Privacy

- Title, artist and duration of the current song are sent to [LRCLIB](https://lrclib.net) to find lyrics,
  and to the iTunes Search API for search results and missing covers.
- To pick the text colour Kinetika looks at the screen **in memory only** — frames are never saved or sent.
- To follow the singer (word timing, the red-hot effect on screams) it listens to what Windows is playing,
  also **in memory only**: a few numbers per moment (loudness, brightness), never recorded, saved or sent.
- **Exact timing by voice** (optional, tray menu) recognises the sung words with
  [whisper.cpp](https://github.com/ggml-org/whisper.cpp) running **locally on your PC** — short clips of the
  song go only to that local process, never over the network. The learned word times are kept per song in
  `%APPDATA%\Kinetika`. The speech model (181 MB) is downloaded once from whisper.cpp's official page when you switch it on.
- To start a song without Spotify Premium, Kinetika presses Play in the Spotify app through Windows
  accessibility (UI Automation). The Spotify window is kept invisible meanwhile, then returned to the page
  and place it was in.
- Settings, saved playlists and history stay on your PC in `%APPDATA%\Kinetika`.

### Author

Made by **GAMEAU** — news, updates and other programs: **[t.me/repos_github](https://t.me/repos_github)**.

---

## Русский

Kinetika показывает текст песни, которая играет в Spotify, **объёмными 3D-буквами, которые
прилетают и собираются в слово ровно в момент, когда его поют** — в разных местах экрана.
Цвет текста сам подстраивается под фон, поэтому он читается на любых обоях, играх и окнах.
Сверху экрана живёт **«чёлка»** — наведите на неё, и выедет панель управления.

### Возможности

- **Кинетический 3D-текст** — слова собираются из букв в такт песне, короткие фразы появляются в новых местах.
- **Всегда читаемо** — цвет букв подбирается по контрасту с настоящим фоном, в оттенках обложки.
- **Чувствует голос** — слова идут в темпе певца, а затянутый крик раскаляет слово: оно краснеет, дрожит и «кипит», потом остывает.
- **Слышит слова** — локальное распознавание речи (Whisper, по желанию) находит, когда каждое слово действительно спето; песня выучивается во время прослушивания и при следующем — точна с первой секунды.
- **Пульт-чёлка** — перемотка, пауза, вперёд/назад, перемешать, повтор, громкость Spotify, ♥ в любимые треки, показать/скрыть текст.
- **Крутящаяся пластинка** — при смене песни над названием вылетает большая пластинка с обложкой и вращается.
- **Все языки** — текст в 41 письменности: китайский, японский, корейский, арабский и иврит (справа налево), хинди и другие индийские, тайский, греческий, вьетнамский и другие, у каждой свой шрифт Windows.
- **Музыка прямо в панели** — поиск с обложками, ваши плейлисты по ссылке, «Любимые треки» и недавние. Нажали — заиграло, окно Spotify при этом не всплывает.
- **8 шрифтов с кириллицей**, размер текста и синхронизация — в меню трея.
- **Без входа и ключей.** Работает с бесплатным Spotify.

### Установка

1. Скачайте **`Kinetika-Setup-x.y.z.exe`** в [Releases](../../releases/latest).
2. Если Windows пишет «Система Windows защитила ваш компьютер» — **Подробнее → Выполнить в любом случае** (у установщика нет платной подписи).
3. Установите — права администратора не нужны. Ярлыки появятся на рабочем столе и в «Пуске».
4. Включите музыку в Spotify и наведите мышь на язычок вверху экрана.

Без установки — **`Kinetika-Portable-x.y.z.exe`** (запускается медленнее).
Обновление: просто запустите новый Setup поверх старой версии — настройки и выученные песни сохранятся.

**Нужно:** Windows 10 (1809+) или 11, 64-бит · Spotify для ПК (подойдёт бесплатный) · интернет для текстов.

### Как пользоваться

1. **Запустите Spotify** и включите любую песню — текст появится на экране объёмными словами (пока текст загружается, первые секунды может показываться название песни).
2. **Наведите мышь на язычок** вверху экрана — выедет «чёлка»: перемотка, пауза, назад/вперёд, перемешать, повтор, громкость (наведите на значок динамика), **Т** — скрыть/показать текст.
3. **Музыка, не выходя из своего окна:** значок списка справа открывает поиск, ваши плейлисты (вставьте ссылку на плейлист Spotify) и недавние треки. Нажали на песню — заиграла, окно Spotify не всплывает.
4. **Точный тайминг по голосу (по желанию):** правый клик по значку Kinetika в трее → **Точный тайминг по голосу (Whisper)**. В первый раз скачается модель речи (181 МБ). Дальше программа слушает пение и подстраивает слова под него; каждая песня становится точной после первого прослушивания.
5. **Настройте под себя** в меню трея: шрифт, размер текста, синхронизация (раньше/позже), запуск вместе с Windows.

![Настройки в меню трея](docs/images/settings-ru.png)

### Управление

| | |
|---|---|
| Открыть панель | навести мышь на язычок вверху экрана |
| Текст вкл / выкл | кнопка **Т** или `Ctrl` + `Alt` + `T` |
| Скрыть чёлку | `Ctrl` + `Alt` + `L` или клик по значку в трее |
| Шрифт, размер, синхронизация, автозапуск, Whisper | правый клик по значку в трее |

### Если что-то не так

- **Нет текста:** у песни может не быть синхронизированного текста в LRCLIB — тогда показывается только название.
- **Текст чуть раньше или позже:** включите *Точный тайминг по голосу* или подвиньте в трее: *Синхронизация текста*.
- **Песня не включается из поиска:** держите приложение Spotify открытым (можно свёрнутым).
- **Предупреждение SmartScreen:** *Подробнее → Выполнить в любом случае* — у установщика нет платной подписи.

### Конфиденциальность

- Название, исполнитель и длительность трека отправляются в [LRCLIB](https://lrclib.net) за текстом и в iTunes Search — для поиска и обложек.
- Для цвета текста программа смотрит на экран **только в памяти** — кадры не сохраняются и не отправляются.
- Чтобы следовать за голосом (тайминг слов, «раскалённый» текст на криках), программа слушает звук Windows — тоже **только в памяти**: несколько чисел (громкость, яркость), ничего не записывается, не сохраняется и не отправляется.
- **Точный тайминг по голосу** (по желанию, в меню трея) распознаёт спетые слова с помощью [whisper.cpp](https://github.com/ggml-org/whisper.cpp) **локально на вашем ПК** — короткие фрагменты песни уходят только в этот локальный процесс, не в сеть. Выученное время слов хранится по песням в `%APPDATA%\Kinetika`. Модель речи (181 МБ) скачивается один раз с официальной страницы whisper.cpp при включении.
- Чтобы включить трек без Premium, Kinetika нажимает Play в приложении Spotify через специальные возможности Windows. Окно Spotify в это время невидимо, потом возвращается на прежнюю страницу и место.
- Настройки, плейлисты и история — только на вашем компьютере, в `%APPDATA%\Kinetika`.

---

© 2026 GAMEAU · [t.me/repos_github](https://t.me/repos_github) · [License (freeware)](LICENSE) · third-party components and fonts: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)<br>
Kinetika is an independent project and is not affiliated with Spotify AB.
