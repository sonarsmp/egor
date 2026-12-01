# SonarUI — Гайдлайны дизайна и архитектуры (Frontend & Backend)

Документ описывает общие термины, визуальную систему, цветовую палитру, типографику, геометрию и программные контракты для разработки диалоговых меню на базе `sonar-ui-lib` и `sonar-ui-plugin`. Текущая версия проекта нацелена на **Paper 26.3 и Java 25**; модуль библиотеки компилируется только против `paper-api` с `compileOnly`.

---

## Часть I. Внешний дизайн (Visual & Frontend)

### 1. Общие термины UI

| Термин | Описание |
| --- | --- |
| **Panel** (`panel`) | Основная подложка окна диалога (`9-slice`, рамка `2 px`, срезанные внешние углы `1×1 px`). |
| **Card** (`card`) | Полупрозрачный интерактивный блок строки списка (`9-slice`, высота по умолчанию `16 px`). |
| **Pill / Pill Disabled** (`pill`, `pill_disabled`) | Компактная кнопка-пилюля для навигации/пагинации (`22×16 px`). |
| **Divider** (`bar`) | Двухпиксельный горизонтальный разделитель-шов с эффектом лёгкого тиснения. |
| **Sprite** (`sprite`) | Небольшой монохромный белый растровый элемент (например, шевроны `4×7 px`), тонируемый цветом текста при рендере. |
| **ObjectIcon** | Нативный встроенный спрайт Minecraft `8×8 px` (`ATLAS` из атласа или `PLAYER` голова игрока). |
| **Badge** | Правая мета-область карточки (обычно иконка измерения/статуса + короткая подпись). |
| **HitArea** | Невидимая кликабельная зона (`x, y, w, h`) поверх слоя пиксельной графики с тултипом и обработчиком клика. |
| **Fallback Dialog** | Стандартный нативный Paper-диалог (`notice` / `multiAction`), автоматически показываемый при отсутствии ресурспака (если включён `require-resource-pack`). |

---

### 2. Цветовая система (Milky-Black / Smoked Obsidian)

Эстетика строится на приглушённом угольно-молочном фоне с едва заметным холодным фиолетово-сланцевым оттенком, тонким верхним `1 px` bevel-бликом и без жёстких кислотных обводок.

#### Поверхности (PNG 9-slice, RGBA)

| Элемент | Внешний край (`1 px`) | Верхний блик (`1 px`) | Боковой контур | Нижняя тень | Заливка центра |
| --- | --- | --- | --- | --- | --- |
| **Panel** (`panel.png`) | `#0C0C0E` (`91%`) | `#36353A` (`87%`) | `#2E2D32` (`87%`) | `#121215` (`89%`) | `#1C1B1F` (`85%`) |
| **Card** (`card.png`) | `#08080A` (`57%`) | `#4C4B55` (`38%`) | `#3E3D46` (`33%`) | `#121216` (`46%`) | `#34333C` (`32%`) |
| **Pill** (`pill.png`) | `#08080B` (`67%`) | `#54535E` (`45%`) | `#44434D` (`39%`) | `#121216` (`53%`) | `#383742` (`38%`) |
| **Pill Disabled** | `#0A0A0C` (`35%`) | `#302F36` (`22%`) | `#242329` (`16%`) | `#141418` (`25%`) | `#242329` (`16%`) |

#### Интерфейсные цвета (RGB / MiniMessage)

| Токен | HEX | Назначение |
| --- | --- | --- |
| **Title** | `#F0EFF7` | Заголовок окна (обычно `Bold`, без курсива). |
| **Text Primary** | `#E6E5F0` | Основной текст карточек, названия пунктов, подписи кнопок. |
| **Text Muted** | `#8E8D9C` | Вторичные значения, счётчики (`count`), индикатор страниц (`1 / 3`), пустые состояния, названия ключей в тултипе. |
| **Arrow Active** | `#E6E5EE` | Тинт активных спрайтов-стрелок пагинации. |
| **Arrow Disabled** | `#5A5964` | Тинт неактивных спрайтов на первой/последней странице. |
| **Divider Dark** | `#101013` | Верхняя `1 px` линия разделителя (тень шва). |
| **Divider Light** | `#34333B` | Нижняя `1 px` линия разделителя (блик шва). |
| **Accent Action (CTA)** | `#6EE7B7` | Мятный акцент для призыва к действию в тултипе (например, `<small>Click to teleport</small>`). |
| **Brand Gradient** | `#5FFBF1` → `#A855F7` | Фирменный градиент префиксов в чате и системных сообщениях. |
| **Shadow** | `ShadowColor.none()` | На всех фоновых глифах, иконках и тексте UI тень отключена для плоского современного вида. |

---

### 3. Геометрия, сетка и отступы (1 GUI-пиксель)

- **Базовая строка холста:** `ROW = 9 px` (`8 px` высота глифа текста + `1 px` интервал).
- **9-slice рамка:** `border = 2 px` (угловые пиксели `(0, 0)` прозрачны для визуального скругления).
- **Горизонтальные отступы типового списка (`PixelListDialog`):**
  - `OUTER_PAD_X = 9 px` — отступ заголовка и счётчика от краёв панели;
  - `CARD_INSET_X = 7 px` — отступ карточек, разделителя и пилюль от краёв панели;
  - `CARD_PAD_X = 5 px` — внутренний горизонтальный отступ внутри карточки;
  - `ICON_GAP = 5 px` — зазор между левой иконкой `ObjectIcon` (`8 px`) и текстом;
  - `BADGE_ICON_GAP = 3 px` — зазор между иконкой и текстом правого бейджа;
  - `COLUMN_GAP = 12 px` — минимальный зазор между левой меткой и правым бейджем;
  - `HEADER_COUNTER_GAP = 14 px` — минимальный зазор между заголовком и счётчиком.
- **Вертикальный ритм (`y` в пикселях):**
  - Шапка (иконка + заголовок + счётчик): `y = 9 px` (`row = 1`);
  - Разделитель: `y = 19 px` (`#101013`), `y = 20 px` (`#34333B`);
  - Карточки / пустое состояние: `cardY = 23 + 18 * i`, высота `16 px`, шаг `ROW_STRIDE = 18 px`;
  - Текст, иконки и `HitArea` внутри карточки `i`: `rowY = 27 + 18 * i` (высота клика `9 px`);
  - Панель пагинации (если `totalPages > 1`): `pillY = 23 + 18 * count`, `PILL_WIDTH = 22 px`, шеврон `4×7 px` по центру (`x + 9`).
- **Автоширина:** вычисляется по максимуму из шапки, строк и футера, зажимается в `[minWidth, maxWidth]` (по умолчанию `120..300 px`); лишний текст обрезается многоточием `...` через `FontMetrics.fitWithEllipsis(...)`.

---

### 4. Типографика и шрифтовые правила

- **Сброс курсива:** любой локализованный или динамический `Component` приводится к `TextDecoration.ITALIC = false`.
- **SmallCaps:** в MiniMessage используется тег `<small>...</small>` (поддержка зависит от подключённого `SmallCaps`-резолвера; для кириллицы допустим обычный регистр).
- **Две модели вертикального выравнивания (`FontMetrics.needsNativeBaseline`):**
  - **Печатная латиница (`0x20..0x7E`, шрифт `minecraft:default`):** рендерится со смещением `t0..t26` с точностью до `1 px` (с компенсацией `U+E016` `+0.5 px` для жирных глифов с нечётным bold-уширением).
  - **Не-ASCII (кириллица, SmallCaps), кастомные шрифты и `ObjectIcon`:** автоматически выравниваются к базовой линии `row * 9` (`Math.floorDiv(y + 4, 9) * 9`), чтобы текст и встроенные иконки `8×8 px` стояли в одной ровной строке.
- **BiDi-изоляция:** все строки оборачиваются в `\u2066...\u2069` (и `\u2068...\u2069` вокруг текстовых прогонов), чтобы смешанный текст и координаты не нарушали курсорную арифметику.

---

### 5. Иконография и визуальное поведение

- **Атласы целевого клиента Paper `26.3+` (`ObjectIcon.Atlas`):** предметы передаются из `minecraft:items` (например `minecraft:item/lantern`, `minecraft:item/ender_pearl`), блоки — из `minecraft:blocks` (`minecraft:block/grass_block_side`), интерфейсные иконки — из `minecraft:gui`.
- **Головы игроков (`ObjectIcon.PlayerHead`):** поддерживаются режимы `SELF`, `NAME`, `UUID`, `BASE64`, `TEXTURE` с флагом второго слоя `hat`.
- **Удаление белой рамки фокуса:** шейдерный оверлей `FocusOutlineShader` (`gui.fsh` для pack formats `64`, `69`, `75–88`, `97`) отбрасывает `vec4(1.0)` вокруг кликнутого текстового тела диалога.
- **Сдержанная интерактивность:** при наведении на `HitArea` клиент меняет курсор и показывает тултип. Пиксельные скины не имитируют hover/hold-анимацию; изменение состояния выполняется по клику и перерисовывается через `DialogAfterAction.NONE`.

---

## Часть II. Внутренний дизайн (Architecture & Backend)

### 1. Модульная структура и границы ответственности

| Модуль | Назначение | Допустимые зависимости |
| --- | --- | --- |
| **`sonar-ui-lib`** | Ядро рендеринга, метрики шрифтов, генератор ресурспака, менеджер сессий, базовые компоненты (`PixelListDialog`). | Только `paper-api` (`compileOnly`). **Запрещены:** DI-фреймворки (`javax.inject`), парсеры конфигов (`Configurate`), код конкретных плагинов. |
| **`sonar-ui-plugin`** (`SonarUI`) | Единственный владелец рантайма на сервере: хранит активный `DialogPackAssets`, слушает клики, регистрирует `SonarUi` в `ServicesManager`, даёт админ-команды. | `paper-api` (`compileOnly`), `:sonar-ui-lib` (`implementation`, **без релокации**). |
| **Плагины-потребители** (`Base` и др.) | Бизнес-логика команд, конфигов, локализации и конкретных меню (`HomesDialog`, `WarpsDialog`). | `:sonar-ui-lib` (`compileOnly`), `depend = ["SonarUI"]` в `plugin.yml`. Сериализаторы конфига (напр. `ObjectIconSerializer`) живут внутри плагина, если он релоцирует свои библиотеки. |

---

### 2. Основные сервисы и методы (`org.gepron1x.sonarui`)

#### Получение общего API
```java
SonarUi ui = SonarUi.requireService(); // или SonarUi.service() -> @Nullable
```
- Плагин регистрируется в `Bukkit.getServicesManager()` под интерфейсом `SonarUi`.
- При использовании Dagger/DI сервис пробрасывается через `@Provides @Singleton`.

#### Построение произвольного диалога (Low-level Canvas API)
- `PixelCanvas canvas = ui.createCanvas(width, height)` — создаёт холст, привязанный к текущему снимку `DialogPackAssets`.
- Примитивы рисования:
  - `canvas.nineSlice(skinKey, x, y, w, h)` — фон панели/карточки/пилюли;
  - `canvas.bar(x, y, w, rgb)` — горизонтальный цветной `1 px` бар / разделитель;
  - `canvas.sprite(spriteKey, x, y, tint)` — растровый спрайт с tint-окраской;
  - `canvas.text(component, x, y, fallbackColor)` — вывод `Component` с поддержкой `ObjectIcon`, `FontMetrics` и автоусечения;
  - `canvas.hit(x, y, w, h, tooltip, player -> ...)` — регистрация кликабельной зоны.
- Компиляция и показ:
  - `Dialog dialog = ui.compile(player, canvas, closeLabel, pluginOwner)`
  - `player.showDialog(dialog)`

#### Типовой списочный диалог (`PixelListDialog`)
- `ui.listDialog().show(player, model, page)`
- `PixelListDialog.Options(pageSize, minWidth, maxWidth, requireResourcePackOverride, ownerPlugin)` — конфигурация размеров, пагинации и владельца сессии (`null` для `requireResourcePackOverride` наследует глобальную настройку `SonarUI`).
- `PixelListDialog.Model(...)` и `PixelListDialog.Entry(icon, label, badgeIcon, badge, tooltip, onClick)`.

#### Типографика и ширина (`FontMetrics` / `VanillaFontWidths`)
- `ui.fontMetrics().width(component)` — точная ширина в GUI-пикселях (учитывает `default-widths.bin.gz`, bold и `OBJECT_ADVANCE = 8`).
- `ui.fontMetrics().fitWithEllipsis(component, maxWidth)` — обрезка до ширины бюджета без разрыва `ObjectIcon`.

#### Ресурспак и расширение ассетов (`DialogPackAssets` / `SonarUi`)
- Встроенные ключи (`ui.assets().panelSkin()`, `cardSkin()`, `pillSkin()`, `pillDisabledSkin()`, `arrowLeftSprite()`, `arrowRightSprite()`).
- Регистрация кастомных ассетов сторонними плагинами:
  - `ui.registerNineSlice(key, bufferedImage, top, left, bottom, right)`
  - `ui.registerSprite(key, bufferedImage)`
  - `ui.unregisterCustomAsset(key)`
- Управление на сервере: `/sonarui pack` (`/sonarui generate`), `/sonarui reload`, `/sonarui info` (право `sonarui.admin`).
- Асинхронная запись на диск: `DialogPackAssets#exportAsync(Path)` → `ExportResult(path, bytes, sha1Hex, glyphCount, sheetCount)` через `.tmp` + атомарный `Files.move`.
- Встроенный HTTP-сервер на Javalin для раздачи актуального ресурспака:
  - `web-server.enabled: true` запускает сервер вместе с плагином; `host`, `port` и `path` задают адрес;
  - `web-server.public-url` указывается при работе за reverse proxy (например, `https://packs.example.com`);
  - `GET`/`HEAD <path>` отдают ZIP из памяти, поэтому ответ всегда совпадает с активными ассетами движка; `ETag` и заголовок `X-SonarUI-Pack-Sha1` содержат SHA-1, а `GET /health` используется для health-check;
  - управление: `/sonarui web`, `/sonarui web start|stop|restart`; URL также показывается в `/sonarui info` и после `/sonarui pack`.
- Автоматическая отправка ресурспака при подключении:
  - `pack.send-on-join: true` отправляет пак в `AsyncPlayerConnectionConfigureEvent` (configuration phase) через `ResourcePackRequest` при наличии доступного URL веб-сервера;
  - `pack.required` делает пак обязательным (отказ клиента завершает подключение), `pack.prompt` задаёт MiniMessage-подсказку, `pack.load-timeout-seconds` ограничивает ожидание;
  - ожидание завершается terminal-callback'ом Adventure, `PlayerConnectionCloseEvent` или таймаутом; блокируется только async-поток события, но не main thread.

---

### 3. Правила надёжности, безопасности и производительности

1. **Изоляция кликов (Anti-Spoof):** каждый диалог получает одноразовый `sessionId` и `nonce`, сериализованные в SNBT `{s:"...",n:...,a:"..."}` на канале `sonarui:dialog/click`. Устаревшие/поддельные клики молча игнорируются `DialogSessionManager`.
2. **Очистка по владельцу:** при выключении или перезагрузке зависимого плагина вызывается `ui.sessions().clearOwner(this)` — это сбрасывает только его открытые сессии, не затрагивая окна других плагинов.
3. **Неблокирующий поток сервера:** экспорт ZIP-архива ресурспака, загрузка данных из БД и телепортация всегда выполняются асинхронно; в основном потоке собираются только лёгкие `Component` и вызывается `player.showDialog(...)`.
4. **Перелистывание без мерцания:** `PixelDialogCompiler` выставляет `DialogBase.DialogAfterAction.NONE`, поэтому пагинация перерисовывает окно на месте без закрытия диалога, а закрытие перед действием (`sessions.close(player)`) выполняется явно только при клике по итоговой карточке.
5. **Повторная проверка прав в колбэке:** проверка `player.hasPermission(...)` выполняется не только при открытии меню, но и внутри `onClick` (например, как в `WarpsDialog`), на случай изменения прав пока окно открыто.
---

## Часть III. Расширение Dialog API и интерактивные формы

### 1. `DialogSpec`, `SonarDialog` и нативный footer Paper

- `ui.dialogBuilder()` создаёт fluent-билдер гибридного диалога. В `DialogSpec` задаются
  `title`, `externalTitle`, `canCloseWithEscape`, `pause`, `afterAction`, `PixelCanvas`,
  нативные `DialogBody`, входы и тип footer.
- Обычный пиксельный диалог по умолчанию имеет пустой нативный заголовок: заголовок
  рисуется на холсте. Для режима без ресурспака задавай `fallbackTitle` и
  `fallbackBody`; такой вариант не зависит от текстурного ресурспака и использует
  `DialogAfterAction.CLOSE`.
- `DialogFooter` покрывает все пять типов Paper: `Notice`, `Confirmation`, `MultiAction`,
  `DialogList` (через `RegistrySet<Dialog>`) и `ServerLinks`. Кнопки с
  `DialogActionHandler` получают `DialogClickContext` и значения нативных полей.
- `DialogRegistry.register(bootstrapContext, key, spec)` предназначен только для статических
  диалогов: без `PixelCanvas` и без сессионных callback'ов. Регистрация выполняется
  в `PluginBootstrap#bootstrap(BootstrapContext)` через `RegistryEvents.DIALOG.compose()`.

### 2. Нативные `DialogInput` и типизированные значения

- `DialogInputSpec` описывает текстовое поле, boolean, числовой диапазон и single option.
  Ширина `0` означает подобрать ширину по `PixelCanvas` (или стандартный размер без холста).
  Для многострочного поля используй `Text.multiline(maxLines, height)`.
- `InputKey<T>` — типизированный ключ. Есть чтение текста, boolean и числа, парсеры
  целого/десятичного текста и числового диапазона, enum-опции, непустой строки и проверки
  регулярного выражения. `DialogInputSpec.fromEnum(...)` автоматически строит варианты из enum.
- `DialogValues` — неизменяемый view значений из `DialogResponseView`. При перерисовке
  он также хранит локальные значения пиксельных контролов; `DialogInputSpec` использует
  предыдущий ответ как новое начальное значение, поэтому введённый текст и выбор не теряются.
- Валидатор формы возвращает `Optional<Component>`: пустое значение означает успех,
  иначе форма перерисовывается и показывает сообщение ошибки. Пользовательские сообщения
  и подписи передаются как `Component`, чтобы вызывающий плагин мог локализовать их.

### 3. Сессии и обработчики действий

- Новый callback имеет тип `DialogActionHandler` и получает
  `DialogClickContext(Audience, @Nullable Player, UUID playerId, DialogValues)`.
  Для обычного игрового соединения доступен `Player`; в configuration phase его нет,
  используйте переданный `Audience` и UUID.
- Старые `PixelCanvas.hit(..., Consumer<Player>)` и
  `DialogSessionManager.activate(..., Consumer<Player>)` оставлены как совместимый API.
  Для новых callback'ов используйте `PixelCanvas.hitAction(...)` и `activateActions(...)`.
- `/sonarui demo` показывает эталонные экраны (`list`, `confirm`, `sliders`, `native`,
  `auction`). Для проверки генератора после новых ассетов выполните `/sonarui pack`.
- `showAndAwait(PlayerConfigurationConnection, DialogSpec)` возвращает
  `CompletableFuture<DialogResult>` и завершается по session-backed действию, явному закрытию
  либо закрытию соединения. `PlayerConnectionCloseEvent` очищает незавершённые сессии. Не
  блокируй main thread; ожидание, если оно необходимо для `AsyncPlayerConnectionConfigureEvent`,
  выполняется только в его async-контексте. Для надёжного завершения требуется хотя бы одна
  session-backed кнопка/HitArea; helper сам выключает закрытие по ESC, так как оно не содержит
  серверного click payload.

### 4. Пиксельные строки-контролы

- `PixelToggleRow`, `PixelSliderRow`, `PixelCycleRow`/`PixelTabs` и `PixelButtonRow` рисуются на
  `PixelCanvas` поверх существующих `card`, `pill`, `pill_disabled`, `bar` и tint-спрайтов.
  `PixelSliderRow` сочетает stepper-pill со стрелками и сегментированную шкалу для прямого
  клика. Новые интерактивные состояния добавляются через `hitAction`, не через hover/hold-анимации.
- Все строки следуют ритму `cardY = 23 + 18 * i`, `rowY = 27 + 18 * i`,
  `CARD_HEIGHT = 16 px`, `HitArea` высотой `9 px`; контрольные значения в callbacks
  обновляются через `DialogValues.with(...)` и сохраняются при повторной компиляции.
- Для toggles, checkbox-галочек и slider-knob в атласе предусмотрены
  `checkSprite()`, `crossSprite()` и `sliderKnobSprite()`. Белые спрайты окрашиваются
  `TextColor` на холсте, а поверхности остаются в общей палитре Smoked Obsidian.
- `PixelFormDialog.Builder.canvasHeight(...)` выделяет место для собственных рядов;
  `pixelContent((canvas, metrics, player, values, rerender) -> ...)` позволяет встроить
  `PixelToggleRow`/`PixelSliderRow`/`PixelCycleRow` и обновляет состояние без потери
  введённых native inputs. В plain fallback пиксельный слой заменяется нативным текстом,
  поэтому fallback-сценариям задавай понятные `message`, `body` и `fallbackBody`.

### 5. Короткие примеры: форма и static Registry

```java
InputKey<Boolean> notifications = InputKey.bool("notifications");
InputKey<String> name = InputKey.nonBlankText("name");

ui.formDialog().builder(Component.text("Profile"))
        .message(Component.text("Choose a display name and notification setting."))
        .canvasHeight(84)
        .input(new DialogInputSpec.Text(InputKey.text("name"), Component.text("Name"),
                0, true, "", 48, null))
        .pixelContent((canvas, metrics, player, values, rerender) ->
                new PixelToggleRow(null, Component.text("Notifications"), notifications, true)
                        .render(canvas, metrics, 1, 7, 206, player, values, rerender))
        .validate(values -> values.get(name).isEmpty()
                ? Optional.of(Component.text("Name is required."))
                : Optional.empty())
        .onSubmit(context -> context.audience().sendMessage(
                Component.text("Saved: " + context.values().get(name).orElse(""))))
        .owner(plugin)
        .show(player);
```

Статический, не пиксельный диалог можно добавить в реестр в `PluginBootstrap#bootstrap(BootstrapContext)`:

```java
DialogSpec rules = DialogSpec.builder()
        .title(Component.text("Server rules"))
        .body(DialogBody.plainMessage(Component.text("Be kind to other players.")))
        .footer(DialogFooter.notice(null))
        .afterAction(DialogBase.DialogAfterAction.CLOSE)
        .build();
DialogRegistry.register(bootstrapContext, Key.key("example", "server_rules"), rules);
```

В Registry helper передавай только статические спецификации: без `PixelCanvas`,
`DialogActionHandler` и session-backed `Button.close`. Для обычного hybrid-dialog
используй `ui.dialogBuilder()` и явно определи `fallbackTitle`/`fallbackBody`.

### 6. Декларативный layout (`org.gepron1x.sonarui.layout`) и защита от обрезания

- Для новых меню используй `SonarUi#document()` (`UiDocument`) и фабрику `Ui`
  (`Ui.panel()`, `Ui.row()`, `Ui.column()`, `Ui.grid(cols)`, `Ui.button(...)`,
  `Ui.toggle(...)`, `Ui.slider(...)`, `Ui.cycle(...)`, `Ui.paginator(...)`).
- Обычные меню должны строиться полностью на кастомных кнопках и контролах
  (`DialogFooter.notice(null)`). Нативные виджеты `Ui.nativeText` / `Ui.nativeSlider` /
  `Ui.nativeToggle` / `Ui.nativeSelect` используй только тогда, когда нужен ввод текста с
  клавиатуры или нативный диалог.
- **Защита от обрезания `ScrollableLayout` в клиенте Minecraft:**
  1. Клиент `DialogScreen` всегда обрезает `PlainMessage` (`enableScissor`) ровно по нижней
     границе последнего элемента внутри `ScrollableLayout`.
  2. Если в `Ui.panel()` есть `NativeInputNode`, `UiDocument` автоматически рассчитывает
     `bodyHeight`, сдвигает контейнер вниз через negative-ascent шрифты `r0..r240`, гарантирует
     нижний запас холста минимум `+6 px` под последним вводом и — если футер не задан явно —
     переключает кнопку закрытия в `DialogFooter.multiAction(..., null)` вместо `Notice`.
  3. При добавлении собственных кнопок к диалогу с нативными вводами используй
     `UiDocument.Builder#nativeActions(columns, List.of(...))` (строит `MultiAction` без
     `exitAction`), чтобы кнопки располагались внутри `ScrollableLayout` с зазором `4 px` под
     панелью, а сама панель сохраняла симметричный `padding.bottom = 6..9` и целую нижнюю
     рамку.
- **Выравнивание текста и переходы «Назад»:**
  - ASCII-кнопки без `ObjectIcon` центрируются `PixelLayoutEngine` по `y + 4 px` независимо от
    кратности `9 px`. Кнопки с `ObjectIcon` или кириллицей привязаны к `9 px`-сетке:
    располагай `16 px`-строки на `y % 9 == 5` (`5, 23, 41, 59, 77, 95, 122, ...`), чтобы
    отступы сверху и снизу внутри пилюли были одинаковыми (`+4 px`).
  - Для многостраничных меню передавай `PixelListDialog.Options#withOnClose(...)` и используй
    `DialogSessionManager#activeSessionId` + `closeIfStill(...)` (уже встроено в
    `PixelListDialog`, `PixelConfirmDialog`, `PixelFormDialog`), чтобы клик «Назад» плавно
    открывал предыдущий экран без лишнего `closeDialog()`.

