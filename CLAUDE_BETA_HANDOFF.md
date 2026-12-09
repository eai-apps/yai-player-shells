# YAiPlayer Shells — хэндов для интеграции в актуальную бету

Дата сверки — 9 декабря 2026 года. Результат работы — отдельная нативная Android-сборка для проверки интерфейсов Classic, Vizo и Mate на существующем плеере YAiPlayer. Реализация на Kotlin и Jetpack Compose. Объём работ — оболочки, выбор темы, UI-интеграция с текущими функциями плеера и отдельная инфраструктура сборки Shells. Основной репозиторий YAiPlayer использовался как источник для чтения. Отдельный APK не является новой бетой основного YAiPlayer.

## Две версии, которые важно различать

| Что | Точная привязка |
| --- | --- |
| Исходная база разработки | [eai-apps/YAiPlayer, 12e6f959002244ec7b38b896a3a191e425ec6b58](https://github.com/eai-apps/YAiPlayer/tree/12e6f959002244ec7b38b896a3a191e425ec6b58), 23 ноября 2026 года. |
| Версия Android-кода базы | **YAiPlayer v4.0.7**. У точного коммита базы и [тега v4.0.7](https://github.com/eai-apps/YAiPlayer/releases/tag/v4.0.7) один и тот же Git tree каталога clients/ — cd4c7f0554e71cd57b6c4efac7cfce8dc33f5cab. Тег указывает на 838d5b4c4df425cc72c87b02651be3408b7e8f1b. [Исходный HANDOFF](https://github.com/eai-apps/YAiPlayer/blob/12e6f959002244ec7b38b896a3a191e425ec6b58/HANDOFF.md) сообщает, что тогда в релиз вошла бета 6.08. Это историческая привязка, не целевая бета. |
| Последний выпущенный Shells | **0.2.31.1**, Android versionCode **3101**, [тег](https://github.com/eai-apps/yai-player-shells/releases/tag/v0.2.31.1), исходники **b0769656fc42890d3c5e8ffbe81c3dbff02df3ba**, [CI № 31](https://github.com/eai-apps/yai-player-shells/actions/runs/48304461284). Последующие коммиты main описывают проверки в документации. |
| Цель работы Claude | Актуальная ветка беты, над которой Claude уже работает. Сначала определить и записать её точное имя, SHA, состояние рабочей копии и версию беты. Историческая бета 6.08 и старый main не задают эту цель. |

## Где лежит работа

| Назначение | На компьютере Windows | На GitHub |
| --- | --- | --- |
| Репозиторий оболочек | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells | https://github.com/eai-apps/yai-player-shells |
| Хронологический журнал | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\HANDOFF.md | https://github.com/eai-apps/yai-player-shells/blob/main/HANDOFF.md |
| Настоящий полный хэндов | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\CLAUDE_BETA_HANDOFF.md | https://github.com/eai-apps/yai-player-shells/blob/main/CLAUDE_BETA_HANDOFF.md |
| Сообщение для Claude | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\CLAUDE_BETA_PROMPT.md | https://github.com/eai-apps/yai-player-shells/blob/main/CLAUDE_BETA_PROMPT.md |
| Модули Compose | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\vizo и G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\mate | https://github.com/eai-apps/yai-player-shells/tree/v0.2.31.1/vizo и https://github.com/eai-apps/yai-player-shells/tree/v0.2.31.1/mate |
| Патч адаптеров под старую базу | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\integration\YAiPlayer-Shells.patch | https://github.com/eai-apps/yai-player-shells/blob/v0.2.31.1/integration/YAiPlayer-Shells.patch |
| Сборка, проверка APK, лицензия сборки | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\.github\workflows\preview.yml и G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\integration | https://github.com/eai-apps/yai-player-shells/blob/v0.2.31.1/.github/workflows/preview.yml и https://github.com/eai-apps/yai-player-shells/tree/v0.2.31.1/integration |
| Итоговые APK, архив исходников и SHA256SUMS.txt | G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\local-build\v0.2.31.1 | https://github.com/eai-apps/yai-player-shells/releases/tag/v0.2.31.1 |

Рабочая копия старой базы с адаптерами — C:\Users\evgen\Documents\Codex\2026-11-24\https-github-com-eai-apps-yaiplayer\work\YAiPlayer. Скрипт формирования патча — C:\Users\evgen\Documents\Codex\2026-11-24\https-github-com-eai-apps-yaiplayer\work\package-shells.py. Эти рабочие файлы служат для сверки. Для переноса удобнее закреплённые модули, патч и соответствующий архив из релиза.

Постоянные ссылки тестовых APK:

- ТВ — https://github.com/eai-apps/yai-player-shells/releases/latest/download/YAiPlayer-Shells-tv.apk
- Телефон — https://github.com/eai-apps/yai-player-shells/releases/latest/download/YAiPlayer-Shells-mobile.apk
- Зафиксированный исходный архив — https://github.com/eai-apps/yai-player-shells/releases/download/v0.2.31.1/YAiPlayer-Shells-corresponding-source.tar.gz

Публикация Shells выполнялась с GitHub-логином **eai-apps** через настроенный Git Credential Manager Windows и GitHub Actions. Для чтения использовать публичный репозиторий или уже настроенный GitHub-доступ Claude. Для записи в бету использовать только аккаунт и доступ, которые владелец назначил для этой беты. Токены, пароли и закрытые ключи не передавать. Постоянный ключ Shells предназначен для APK Shells. У беты остаётся её собственная подпись.

## Что сделано по режимам

### Общая оболочка и Classic

- Classic — штатный интерфейс YAiPlayer. В отдельной Shells-сборке добавлен вход «Настройки → Тема оформления», в том числе перед входом в профиль. Classic и Vizo доступны на телефоне. На Android TV доступны Classic, Vizo и Mate.
- Общий компонент ShellModeHost и модель ShellModes находятся в vizo/src/main/kotlin/app/yai/shells/vizo/ShellModes.kt. Выбор сохраняется локально в SharedPreferences с именем yai_shell_appearance, ключ mode. Для переключения используется короткое затухание. ТВ учитывает настройку уровня анимации.
- В оболочках сохранены штатные профиль, гость, учётная запись, PIN, источники и связанные настройки. Экран Classic не был заново реализован. В отдельной тестовой сборке добавлялся вход проверки обновлений, в том числе до входа гостем.

### Vizo на телефоне и ТВ

- Основной экран находится в vizo/src/main/kotlin/app/yai/shells/vizo/VizoHome.kt. Своё оформление, знак Vizo и значки поиска, телепрограммы и настроек, общая цветовая схема YAiPlayer. При пустых источниках предлагается добавление. После подключения на телефоне выводится список категорий, на ТВ сетка из четырёх столбцов, с числом каналов, если оно доступно. Поиск, телепрограмма, избранное, история, продолжение просмотра, аккаунт, плейлисты и настройки подключены через существующие маршруты.
- На телефоне при Vizo убирается нижняя навигация Classic. Общие страницы получают компактный возврат. «Пульт управления» открывает существующую функцию телефона. Mate на телефоне не предусмотрен.
- На ТВ при Vizo скрываются штатные боковая навигация и верхняя панель Classic. VizoSchedule.kt и TvVizoSchedule.kt занимаются панелью телепрограммы рядом с видео. Есть переход на весь экран. Проигрывает текущий плеер YAiPlayer.
- «Добавить источник» открывает варианты M3U, Xtream Codes и Stalker, а затем штатную форму нужного типа. Вложенная страница запоминает, с какого экрана открыта. На ТВ «Плейлисты» ведёт на управление источниками, «Источники телепрограммы» — на управление EPG, «Назад» из этих страниц возвращает в Vizo.
- Плотность сверялась по референсам. Телефон — строки категорий от 52 dp, текст 16 sp, заголовок 18 sp, значки около 21 dp. ТВ — плитки 84 dp с интервалом 7 dp, текст 18 sp, значки 24 dp. Для значков предусмотрены зоны фокуса/нажатия и подписи доступности. Пиксельное совпадение на телефоне не подтверждено.

### Mate на Android TV

- Основной экран и навигация — mate/src/main/kotlin/app/yai/shells/mate/MateHome.kt. При наличии плейлиста открывается телекаталог с тремя областями: каналы, расписание, предпросмотр с описанием. Телекаталог встроен в штатные LiveScreen и LiveStage через ветку Mate. Видео берётся из действующего preview engine, лишние подписи Classic поверх миниатюры убраны. В расписании есть часы и дата, «Эфир», прогресс, архив при наличии у провайдера и описание выбранной передачи. При смене канала состояние архива привязано к каналу.
- Телегиду выделена полная ширина оболочки. «Назад» из плеера возвращает к каналу, «Назад» или Menu на уровне телекаталога открывает меню Mate, «Каналы» возвращают список. Отдельная «Телепрограмма» открывает штатный полный EPG одним нажатием из меню. Управление фокусом пульта и восстановление строки после плеера учтены в адаптерах.
- Меню связано со штатным поиском, архивом, историей, избранным, фильмами, сериалами, записями и загрузками. Быстрые переходы ведут в существующие настройки плеера, записи, плейлистов, XMLTV, телефонного пульта, назначений кнопок, родительского контроля и аккаунта.
- В полноэкранном плеере добавлен правый экран настроек Mate с переходами к качеству, аудио, субтитрам, воспроизведению, экрану, таймеру сна, статистике и дополнительным опциям по доступности. Это адаптация существующих диалогов HUD. Запись канала, остановка, библиотека и открытие файла используют штатные команды YAiPlayer.
- Размеры списка, текста и трёх областей настраивались по 1280×720. Расчётные границы — каналы x=30–384, расписание x=424–786, предпросмотр x=818–1250. Фактический результат зависит от области хоста и настройки масштабирования.

## Что использовано как источник

- Android-код YAiPlayer из указанной ревизии — формы и хранилище источников, профили, ViewModel, экран каналов, EPG и архив, Exo/MPV, записи, пульт, настройки и UpdateManager. В исходниках патча менялись точки подключения, представление, маршруты и фокус. Реализация базы, миграций, провайдеров, протоколов, движков и DVR из старого дерева для переноса не нужна.
- Локальные референсы — G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\pic\Vizo\mob (45 файлов), G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\pic\Vizo\tv (2 файла), G:\evvant\Projects\Projects\TempCode\YAiPlayer-shells\pic\Mate\tv (31 файл), плюс изображения из чата. Материалы использовались для компоновки и размеров. Vizo использует собственные значки и брендинг YAiPlayer. Скриншоты и сторонние логотипы в APK не включены.
- Сравнение функций Mate — https://github.com/Amitk2108/tiviate, https://github.com/romirom11/TiViBro и https://github.com/ohmybahgosh/TiviBro. Смотрели список функций, устройство навигации и ограничения платформ. Исходный код этих проектов в модуль не включён. [Сравнение с точными ревизиями и лицензиями](https://github.com/eai-apps/yai-player-shells/blob/mate/yaiplayer-gpl/MATE-GPL.md).
- Отдельная [GPL-ветка mate/yaiplayer-gpl](https://github.com/eai-apps/yai-player-shells/tree/mate/yaiplayer-gpl) на bbd5f33a5d24a3d3d0f41f6fe967c8ccbd518191 содержит GPLv3 вариант и историю сравнений. Она старее проверенного v0.2.31.1 и не является источником последнего исправления навигации и Chromecast. Локальный worktree — C:\Users\evgen\Documents\Codex\2026-11-24\https-github-com-eai-apps-yaiplayer\work\mate-yaiplayer-gpl. Для последнего кода взять [соответствующие исходники объединённого GPLv3-релиза](https://github.com/eai-apps/yai-player-shells/releases/download/v0.2.31.1/YAiPlayer-Shells-corresponding-source.tar.gz), сохранить уведомления и сверить [условия интеграционной сборки](https://github.com/eai-apps/yai-player-shells/blob/v0.2.31.1/integration/README.md) и [условия самостоятельных исходников](https://github.com/eai-apps/yai-player-shells/blob/v0.2.31.1/LICENSE).
- Плеерные библиотеки и мобильный ТВ-лаунчер были существующими частями YAiPlayer. Использовались Gradle, JDK 25 для Android-клиентов, JDK 17 для ТВ-лаунчера, SDK 37.0, GitHub Actions, aapt/apksigner, SHA-256, ADB, logcat и UI Automator. Для проверки воспроизведения использовался собственный одноэлементный M3U с публичным тестовым HLS Apple, без аккаунта провайдера.

## Карта переноса в бету

1. Сначала прочитай инструкции репозитория и хэндов Claude, зафиксируй ветку беты и HEAD. Сделай отдельную ветку/worktree от актуальной беты. Продолжай от существующих изменений Claude, сохрани незакоммиченные правки.
2. Возьми модули vizo/ и mate/ из **того же** v0.2.31.1, что и архив/патч. Подключи Vizo к мобильному и ТВ Gradle-проектам, Mate — к ТВ. Проверь Compose, зависимости, ресурсы, пакеты и локали в действующей структуре беты.
3. Сверяй патч по блокам. Перенеси общий переключатель режимов, адаптеры и условные ветки UI. Сохрани текущий Classic. Mobile: MainActivity, ProfileGate, MobileShell, MobileNavHost, MobileVizoHome, выбор типа в SetupFlow. TV: MainActivity, ProfileGate, OwnTVShell, TvVizoHome, TvVizoSchedule. Для Mate перенеси экранный слой LiveScreen/LiveStage, возврат фокуса и доступ к EPG, записи, пульту и штатным настройкам. HUD и DownloadsScreen меняй только в местах подключения нужных действий. Для форм используй уже имеющиеся типизированные входы беты, если они есть.
4. Патч к 12e6f959 используй как справочник рядом с актуальной бетой. Целиком его применять к текущей бете или заменять старым архивом каталоги clients/ нельзя. Сохрани нынешние ViewModel, данные, миграции, каталог, логику EPG/архива, аккаунты, PIN, интерфейсы источников, пульт, плагины и все другие доработки Claude. При несовпадении маршрута адаптируй вызов к текущему API. Если функция в бете уже улучшена, подключи к новой оболочке улучшенную реализацию.
5. Оставь у беты её package ID, подпись, versionCode/versionName, название, beta flavor, каналы, настройки и правила обновлений, CI, защиту версии и публикацию. В патче Shells есть отдельные applicationId .shells, BuildConfig, releaseRepo/releaseAssetMarker и отключение собственных веток версии. Они относятся к изоляции тестовых APK. Место кнопки проверки обновлений можно связать со штатным обновлятором текущей беты. Ключ Shells, preview.yml, подпись, workflow доставки и сертификаты в бету не переносятся.
6. Отдельно проверь **подписанный ТВ APK беты** на Chromecast HD. В изолированных Shells 0.2.27.1/0.2.28.1 журнал Android 14 показал VerifyError при загрузке OwnTVShell после входа в любой режим. В 0.2.29.1 для ТВ Shells отключены R8-минификация и зависимое сжатие ресурсов, получился исправный на этой приставке APK. До отдельной проверки беты сохраняй её конфигурацию R8. Если проблема воспроизведётся в бете, сними logcat, проверь разделение большого Compose-экрана и устрани причину отдельно от переноса UI. Не ограничивай проверку debug-сборкой.
7. Подготовь изменения и проверочную сборку для согласованного beta-канала. Укажи базовый и итоговый SHA, какие блоки перенёс, какие вызовы пришлось адаптировать, какие проверки прошли на устройстве. Публикация в основной релиз не входит в эту задачу.

## История самостоятельных APK Shells

- 1.1, 2.1, 3.1 — ранние preview с отладочными подписями. При переходе со старого preview на подписанную линию Android мог потребовать однократное удаление preview из-за отличия сертификата.
- 0.2.6.1 — первый проверенный стабильный канал Shells с отдельным постоянным ключом. 0.2.8.1 и 0.2.10.1 — маршруты записи и пульта, восстановление фокуса с тестом. 0.2.22.1 и 0.2.26.1 — оформление и навигация по референсам, компоновка, локализованные часы. 0.2.27.1 — полный масштаб телекаталога Mate. 0.2.28.1 — ручная проверка обновлений и обработка запроса фокуса, но реальный вылет при входе ещё оставался. 0.2.29.1 — исправление VerifyError в подписанной ТВ-сборке. 0.2.31.1 — надписи и назначения трёх переходов Vizo/Mate, прямой возврат в Vizo.
- Отдельные package ID — com.yai.iptv.player.tv.shells и com.yai.iptv.player.mobile.shells. Обновлятор фильтрует APK по платформе. Сборка и артефакты только в yai-player-shells. Самостоятельная сборка проверяла APK, модули, ARM64/ARMv7, пакет, versionCode, SHA-256 и сертификат. Архив содержит соответствующий исходный код.
- Для воспроизведения самостоятельной сборки используй исходный архив и workflow закреплённого тега. Перед использованием патча на **чистой старой базе** проверяется git apply --check. Release-цель — :app:assembleStandardRelease, в Shells использовались -Pshells.updates=true и -Powntv.corePath с точным путём к ядру. APK для публикации подписывает GitHub Actions. Сборку актуальной беты Claude делай её собственным процессом.

## Что проверено

| Проверка | Результат |
| --- | --- |
| GitHub Actions 0.2.31.1 | APK телефона, APK ТВ, тест ТВ GuideRowFocusArgsTest, публикация. Проверены подписи, суммы, пакеты, номера, ARM ABI, состав оболочек, включённый self-update, ссылки и соответствующий исходный архив. |
| Установка поверх и OTA на Chromecast HD / Android 14 | В 0.2.29.1 увидели 0.2.31.1 на стартовом экране и загрузили APK через «Обновить сейчас». Владелец разрешил Android установку для Shells и подтвердил её. После обновления ADB показал тот же пакет, 0.2.31.1 и versionCode 3101. |
| Вход на реальном ТВ | Ранний VerifyError воспроизвёлся по logcat и был устранён в ТВ Shells 0.2.29.1. После OTA проверен вход гостем в Vizo, также открывалась и использовалась Mate в том же гостевом профиле. |
| Vizo на ТВ | Выбрали локальный файл M3U из хранилища Shells, владелец сохранил источник. По ADB видны категория и канал Shells QA. EXO 720p, MediaSession PLAYING, полноэкранный режим и возврат назад. Открыты поиск, управление плейлистами, EPG-источники и возврат в Vizo. |
| Mate на ТВ | Тот же источник и канал, возврат из плеера в каналы и меню. «Телепрограмма» из библиотеки открылась одним нажатием. «Библиотека → Записи и загрузки» показала запись Vizo и запустила её, MediaSession PLAYING. |
| Запись и обмен между оболочками | Контекстное меню одного и того же тестового канала, старт и остановка в обеих оболочках. Файлы TS на реальном Chromecast — 63 263 692 байта из Vizo и 18 587 372 байта из Mate. Тестовые плейлист и записи оставлены в гостевом профиле. |

Остались проверки: актуальная подписанная бета на Chromecast, реальный телефон, широкий проход кнопок Classic и всех пунктов двух оболочек, сохранение темы при перезапуске и переходах профилей, кнопки и прокрутка пульта при заполненном EPG, настоящие Xtream и Stalker, XMLTV и архив провайдера, запись по расписанию и после перезапуска, телефонный пульт, разные аудиодорожки и субтитры, полный PIN/аккаунтный сценарий, визуальная сверка размеров на устройствах. Проверенные результаты относятся только к указанным версиям и тестовым данным.

Расширенная хронология — в HANDOFF.md рядом с этим файлом. Готовое задание владельца — в CLAUDE_BETA_PROMPT.md.

## Точный список затронутых файлов старой базы

Пути ниже относительны каталогу YAiPlayer в соответствующем исходном архиве. Их перечень извлечён из заголовков патча. Отдельные vizo/ и mate/ находятся в соседнем каталоге yai-player-shells.

- `clients/android-mobile/app/build.gradle.kts`
- `clients/android-mobile/app/proguard-rules.pro`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/MainActivity.kt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/OwnTVMobileApp.kt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/ui/nav/MobileNavHost.kt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/ui/profiles/ProfileGate.kt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/ui/setup/SetupFlow.kt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/ui/shell/MobileShell.kt`
- `clients/android-mobile/build.gradle.kts`
- `clients/android-mobile/settings.gradle.kts`
- `clients/android-mobile/tools/i18n/safe_literals.txt`
- `clients/android-tv/app/build.gradle.kts`
- `clients/android-tv/app/proguard-rules.pro`
- `clients/android-tv/app/src/main/java/tv/own/owntv/MainActivity.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/OwnTVApp.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/downloads/DownloadsScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/epg/EpgScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/live/LiveScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/live/LiveStage.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/profiles/ProfileGate.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/settings/ManageSourcesScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/setup/AddSourceScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/shell/OwnTVShell.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/shell/components/SettingsScreen.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/player/PlayerHud.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/player/PlayerHudChrome.kt`
- `clients/android-tv/settings.gradle.kts`
- `clients/android-tv/tools/i18n/safe_literals.txt`
- `clients/android-mobile/app/src/main/java/tv/own/owntv/mobile/ui/nav/MobileVizoHome.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/shell/TvVizoHome.kt`
- `clients/android-tv/app/src/main/java/tv/own/owntv/features/shell/TvVizoSchedule.kt`
