# SonarUI: декларативный API для плагинов

Практический гайд для Paper-плагинов, которые используют `sonar-ui-lib` через
декларативный layout API. Цель — собирать диалоги как дерево компонентов, а не
вручную рисовать пиксели и выставлять координаты.

Актуально для **Paper 26.3+, Java 25, SonarUI 1.3.x**.

> Для новых экранов используй `Ui` + `UiDocument`.
> `PixelCanvas`, `PixelListDialog` и ручные `x/y` — низкоуровневый/legacy-путь,
> только для случаев, которые действительно нельзя выразить декларативно.

---

## 1. Что подключается

`sonar-ui-lib` — compile-time API. В рантайме классы предоставляет плагин
**SonarUI**. Не шейдь библиотеку в свой jar: интерфейс `SonarUi` должен быть
одним и тем же классом для `ServicesManager`.

```kotlin
repositories {
    mavenCentral()
    maven("https://repo.decalium.ru/snapshots/")
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:26.3.build.+")
    compileOnly("org.gepron1x:sonar-ui-lib:1.3.0-SNAPSHOT")
}
```

`plugin.yml`:

```yaml
depend: [SonarUI]
```

Если плагин также самостоятельно работает с ресурспаками через `sonar-packs-api`,
добавь `softdepend: [SonarPacks]` и следуй отдельному `SONAR_PACKS.md`. Для обычного
использования SonarUI это не нужно: SonarUI сам регистрирует свой пак в SonarPacks.

Javadoc API:

```text
https://repo.decalium.ru/javadoc/snapshots/org/gepron1x/sonar-ui-lib/1.3.0-SNAPSHOT
```

---

## 2. Получение сервиса

```java
SonarUi ui = SonarUi.requireService();
```

- `SonarUi.service()` возвращает `@Nullable`.
- `SonarUi.requireService()` бросает исключение, если SonarUI не включён.
- Сервис регистрируется в `Bukkit.getServicesManager()`, поэтому его можно
  прокидывать через DI как обычный singleton.

---

## 3. Как работает декларативный UI

```text
Ui-фабрики → дерево UiNode → UiDocument
                              ├─ измеряет размеры
                              ├─ раскладывает элементы
                              ├─ рисует PixelCanvas
                              ├─ подключает native inputs
                              └─ показывает Paper dialog
```

Плагин описывает **что** должно быть на экране:

```java
ColumnNode root = Ui.panel()
        .add(Ui.header(icon, Component.text("Title")))
        .add(Ui.divider())
        .add(Ui.text("Some text"));

ui.document()
        .root(root)
        .viewer(player)
        .owner(plugin)
        .show(player);
```

Не нужно считать координаты, отступы и ширину глифов. Это делает layout engine.

---

## 4. Минимальный диалог

```java
import net.kyori.adventure.key.Key;
import net.kyori.adventure.text.Component;
import org.bukkit.entity.Player;
import org.bukkit.plugin.Plugin;
import org.gepron1x.sonarui.SonarUi;
import org.gepron1x.sonarui.icon.ObjectIcon;
import org.gepron1x.sonarui.layout.ColumnNode;
import org.gepron1x.sonarui.layout.Palette;
import org.gepron1x.sonarui.layout.Ui;

public void openProfile(Player player, Plugin plugin, SonarUi ui) {
    ColumnNode root = Ui.panel();
    root.add(Ui.header(
            ObjectIcon.atlas(Key.key("minecraft", "item/player_head")),
            Component.text("Profile")
    ));
    root.add(Ui.divider());
    root.add(Ui.text("Welcome to the server.").color(Palette.TEXT));

    ui.document()
            .root(root)
            .autoWidth(180, 320)
            .viewer(player)
            .title(Component.text("Profile"))
            .owner(plugin)
            .show(player);
}
```

Что здесь важно:

- `Ui.panel()` уже задаёт фон панели, внутренние отступы и gap.
- `Ui.header(...)` создаёт стандартную шапку с иконкой и заголовком.
- `title(...)` — заголовок fallback-диалога, когда у игрока нет ресурспака.
- `owner(plugin)` привязывает сессию к плагину и позволяет корректно очищать её
  при выключении плагина.
- `viewer(player)` нужен для `ObjectIcon.PlayerHead` и player-dependent контента.

---

## 5. Фабрики `Ui`

| Фабрика | Результат | Назначение |
|---|---|---|
| `Ui.panel()` | `ColumnNode` | стандартная панель с padding и gap `2` |
| `Ui.card()` | `ColumnNode` | карточка/строка с card-фоном |
| `Ui.row()` | `RowNode` | горизонтальный flex |
| `Ui.column()` | `ColumnNode` | вертикальный flex без фона |
| `Ui.grid(columns)` | `GridNode` | сетка с равными колонками |
| `Ui.grid(Size...)` | `GridNode` | сетка с явными треками |
| `Ui.gridAutoFill(minWidth)` | `GridNode` | адаптивная сетка |
| `Ui.header(icon, title)` | `RowNode` | готовая шапка |
| `Ui.header(icon, title, right)` | `RowNode` | шапка с правым текстом |
| `Ui.text(Component)` / `Ui.text(String)` | `TextNode` | текст |
| `Ui.icon(ObjectIcon)` | `IconNode` | иконка |
| `Ui.iconText(ObjectIcon, Component)` | `IconTextNode` | иконка + текст |
| `Ui.sprite(Key)` | `IconNode` | спрайт из ресурспака |
| `Ui.spriteText(Key, Component)` | `IconTextNode` | спрайт + текст |
| `Ui.divider()` | `DividerNode` | стандартный разделитель |
| `Ui.bar(rgb, height)` | `DividerNode` | цветной бар |
| `Ui.spacer()` / `Ui.spacer(Size)` | `SpacerNode` | распорка |
| `Ui.button(Component)` | `ButtonNode` | кнопка-пилюля |
| `Ui.button(ObjectIcon, Component)` | `ButtonNode` | кнопка с иконкой |
| `Ui.button(Key, Component)` | `ButtonNode` | кнопка со спрайтом |
| `Ui.toggle(InputKey<Boolean>, label, initial)` | `ToggleNode` | переключатель |
| `Ui.slider(InputKey<Float>, label, min, max, step, initial)` | `SliderNode` | слайдер |
| `Ui.cycle(InputKey<String>, options, initialId)` | `CycleNode` | переключатель вариантов |
| `Ui.paginator(page, totalPages)` | `PaginatorNode` | пагинация |
| `Ui.nativeText(...)`, `Ui.nativeToggle(...)`, `Ui.nativeSlider(...)`, `Ui.nativeSelect(...)` | `NativeInputNode` | нативные поля Paper |

---

## 6. Размеры, отступы и выравнивание

### `Size`

```java
Size.px(120)          // фиксированные пиксели
Size.fill()           // 100% доступной ширины/высоты
Size.percent(50)      // 50%
Size.fr(1)            // доля свободного места
Size.auto()           // по содержимому
Size.auto(80, 240)    // по содержимому в пределах min..max
Size.rows(3)          // 3 * 9 px
```

Пример:

```java
Ui.row()
        .width(Size.fill())
        .height(Size.px(16))
        .gap(5)
        .alignItems(Align.CENTER)
        .justify(Justify.SPACE_BETWEEN);
```

### `Insets`

```java
Insets.NONE
Insets.all(4)
Insets.symmetric(2, 6)      // vertical, horizontal
Insets.of(4, 5, 4, 5)       // top, right, bottom, left
Insets.panel()              // стандартные отступы панели
Insets.card()               // стандартные отступы карточки
```

### Стилизация любого `UiNode`

`ColumnNode`, `RowNode`, `GridNode`, `TextNode`, `ButtonNode`, `ToggleNode` и
остальные наследуют fluent-методы:

```java
node.width(Size.fill())
        .height(16)
        .padding(Insets.card())
        .margin(0, 2)
        .alignSelf(Align.CENTER)
        .colSpan(2)
        .rowSpan(1)
        .surface(Surface.CARD)
        .tooltip(Component.text("Hint"))
        .onClick(context -> { ... });
```

Не используй `margin`/`padding`/`width` как замену нормальной структуры
`panel → row → card`: сначала выбирай правильный контейнер, потом корректируй.

---

## 7. Текст, иконки и карточки

```java
root.add(Ui.text("Primary text").color(Palette.TEXT));
root.add(Ui.text("Muted text").color(Palette.MUTED));
root.add(Ui.text("Bold").bold(true));
```

`TextNode` автоматически обрезает слишком длинный текст многоточием. Не вызывай
`FontMetrics.fitWithEllipsis(...)` вручную — это нужно только низкоуровневому canvas.

Иконки:

```java
// Ванильный предмет/блок
ObjectIcon atlas = ObjectIcon.atlas(Key.key("minecraft", "item/compass"));

// Голова игрока
ObjectIcon head = ObjectIcon.selfHead();
ObjectIcon other = ObjectIcon.playerUuid(uuid);

// Спрайт из ресурспака
Key sprite = Key.key("myplugin", "ui/coin");
```

Карточка со строкой:

```java
RowNode row = Ui.row()
        .width(Size.fill())
        .justify(Justify.SPACE_BETWEEN)
        .alignItems(Align.CENTER);

row.add(Ui.iconText(atlas, Component.text("Compass")).color(Palette.TEXT));
row.add(Ui.text("x1").color(Palette.MUTED));

root.add(Ui.card().add(row).onClick(context -> {
    Player player = context.player();
    if (player != null) {
        player.sendMessage(Component.text("Clicked"));
    }
}));
```

Для правого бейджа используй `Ui.row()` с `Justify.SPACE_BETWEEN`, а не
абсолютное позиционирование.

---

## 8. Кнопки

```java
Ui.button(Component.text("Save"))
        .accent()
        .onClick(context -> save(context));

Ui.button(ObjectIcon.atlas(Key.key("minecraft", "item/barrier")), Component.text("Cancel"))
        .danger()
        .onClick(context -> context.audience().closeDialog());

Ui.button(Component.text("Disabled"))
        .disabled(true);
```

Методы:

- `.icon(ObjectIcon)` или `.sprite(Key)` — левая иконка;
- `.color(TextColor)`, `.accent()`, `.danger()`;
- `.bold(true)`;
- `.disabled(true)` — переключает disabled-скин;
- `.gap(px)` — расстояние между иконкой и текстом;
- `.align(Align)` — выравнивание содержимого;
- `.onClick(DialogActionHandler)` — клик.

Не рисуй кнопку как `card` + `text` вручную. Для кнопок есть `ButtonNode`.

---

## 9. `InputKey` и `DialogValues`

`InputKey<T>` — типизированный ключ значения. Один и тот же ключ используется
в контроле и при чтении результата.

```java
private static final InputKey<Boolean> SOUNDS = InputKey.bool("sounds");
private static final InputKey<Float> VOLUME = InputKey.number("volume");
private static final InputKey<String> MODE = InputKey.option("mode");
```

Популярные фабрики:

```java
InputKey.text("name")
InputKey.nonBlankText("name")
InputKey.bool("enabled")
InputKey.number("amount")
InputKey.numberRange("amount", 1, 100)
InputKey.integerNumber("count")
InputKey.decimalNumber("price")
InputKey.integerText("count")
InputKey.decimalText("price")
InputKey.option("mode")
InputKey.enumOption("mode", MyEnum.class)
InputKey.regexText("code", Pattern.compile("[A-Z0-9]{6}"))
InputKey.mappedOption("id", mapper)
```

`DialogValues` — immutable-снимок значений:

```java
DialogValues values = context.values();

boolean sounds = values.get(SOUNDS).orElse(true);
float volume = values.get(VOLUME).orElse(45f);
String mode = values.require(MODE);
```

При перерисовке передавай текущие значения в документ:

```java
ui.document()
        .values(context.values())
        .show(player);
```

Так нативные поля и пиксельные контролы сохраняют введённые значения.

---

## 10. Действия и контекст клика

```java
.onClick(context -> {
    Audience audience = context.audience();
    Player player = context.player();     // null в configuration phase
    UUID playerId = context.playerId();
    DialogValues values = context.values();
});
```

Правила:

- проверяй права внутри обработчика, а не только при открытии меню;
- не храни `Player` в статике — бери его из контекста;
- для закрытия используй `context.audience().closeDialog()`;
- после изменения состояния пересобери документ, а не пытайся менять уже
  скомпилированный dialog вручную.

---

## 11. Экран с пагинацией

```java
private static final int PAGE_SIZE = 6;

private void openWarps(Player player, int requestedPage, DialogValues values) {
    int totalPages = Math.max(1, (warps.size() + PAGE_SIZE - 1) / PAGE_SIZE);
    int page = Math.clamp(requestedPage, 0, totalPages - 1);

    ColumnNode root = Ui.panel();
    root.add(Ui.header(
            ObjectIcon.atlas(Key.key("minecraft", "item/compass")),
            Component.text("Warps"),
            Component.text((page + 1) + " / " + totalPages)
    ));
    root.add(Ui.divider());

    int from = Math.min(page * PAGE_SIZE, warps.size());
    int to = Math.min(from + PAGE_SIZE, warps.size());

    if (from == to) {
        root.add(Ui.text("No warps available").color(Palette.MUTED));
    }

    for (Warp warp : warps.subList(from, to)) {
        RowNode row = Ui.row()
                .width(Size.fill())
                .justify(Justify.SPACE_BETWEEN)
                .alignItems(Align.CENTER);

        row.add(Ui.iconText(
                ObjectIcon.atlas(Key.key("minecraft", "item/ender_pearl")),
                Component.text(warp.name())
        ).color(Palette.TEXT));
        row.add(Ui.text(warp.world()).color(Palette.MUTED));

        root.add(Ui.card()
                .add(row)
                .onClick(context -> {
                    Player target = context.player();
                    if (target == null || !target.hasPermission("warps.use")) {
                        return;
                    }
                    target.teleport(warp.location());
                    context.audience().closeDialog();
                }));
    }

    if (totalPages > 1) {
        root.add(Ui.paginator(page, totalPages)
                .onPageChange((context, targetPage) ->
                        openWarps(player, targetPage, context.values())));
    }

    ui.document()
            .root(root)
            .autoWidth(200, 360)
            .viewer(player)
            .values(values)
            .title(Component.text("Warps"))
            .fallbackBody(DialogBody.plainMessage(
                    Component.text("Open this menu with the server resource pack installed.")
            ))
            .owner(plugin)
            .show(player);
}
```

Ключевые моменты:

- `page` хранится в аргументе метода, а не в статическом состоянии;
- `context.values()` переносит значения контролов на следующую страницу;
- `onPageChange` пересобирает документ, а не закрывает его;
- для необязательных элементов используй `addIf(condition, () -> node)`;
- `owner(plugin)` обязателен для корректной очистки сессий.

---

## 12. Toggle, slider и cycle

```java
private static final InputKey<Boolean> SOUNDS = InputKey.bool("sounds");
private static final InputKey<Float> VOLUME = InputKey.number("volume");
private static final InputKey<String> MODE = InputKey.option("mode");

private void openSettings(Player player, DialogValues values) {
    // Первый вызов: openSettings(player, DialogValues.empty());
    ColumnNode root = Ui.panel();
    root.add(Ui.header(
            ObjectIcon.atlas(Key.key("minecraft", "item/redstone")),
            Component.text("Settings")
    ));
    root.add(Ui.divider());

    root.add(Ui.toggle(SOUNDS, Component.text("Sounds"), true)
            .onChange(context -> openSettings(player, context.values())));

    root.add(Ui.slider(VOLUME, Component.text("Volume"), 0f, 100f, 5f, 45f)
            .valueLabel(value -> Component.text(Math.round(value) + "%"))
            .onChange(context -> openSettings(player, context.values())));

    root.add(Ui.cycle(MODE, List.of(
            new PixelCycleRow.Option("low", Component.text("Low")),
            new PixelCycleRow.Option("medium", Component.text("Medium")),
            new PixelCycleRow.Option("high", Component.text("High"))
    ), "medium")
            .onChange(context -> openSettings(player, context.values())));

    ui.document()
            .root(root)
            .autoWidth(200, 340)
            .viewer(player)
            .values(values)
            .title(Component.text("Settings"))
            .owner(plugin)
            .show(player);
}
```

`onChange` получает контекст, в котором `values()` уже содержит новое значение
контрола. Поэтому достаточно пересобрать документ с этими значениями.

---

## 13. Сетки

```java
GridNode grid = Ui.grid(2)
        .gap(2)
        .add(card("First"))
        .add(card("Second"))
        .add(card("Third"))
        .add(card("Fourth"));

// Адаптивная сетка под ширину панели
GridNode adaptive = Ui.gridAutoFill(120).gap(2).add(cards);

// Ячейка на две колонки
grid.cell(2, 1, Ui.text("Wide row").color(Palette.MUTED));
```

`GridNode` хорошо подходит для каталогов, карточек предметов и плиточных меню.
Для обычных списков чаще достаточно `ColumnNode` + `Ui.card()`.

---

## 14. Нативные поля Paper

Для ввода с клавиатуры используй `NativeInputNode`, а не самодельный текстовый
ввод:

```java
private static final InputKey<String> NAME = InputKey.nonBlankText("name");
private static final InputKey<Float> PRICE = InputKey.numberRange("price", 1f, 1_000_000f);

ColumnNode root = Ui.panel();
root.add(Ui.header(icon, Component.text("Create lot")));
root.add(Ui.nativeText(NAME, Component.text("Name")));
root.add(Ui.nativeSlider(PRICE, Component.text("Price"), 1f, 1_000_000f, 100f, 100f));

ui.document()
        .root(root)
        .owner(plugin)
        .nativeActions(1, List.of(
                DialogFooter.Button.action(Component.text("Create"), context -> {
                    String name = context.values().require(NAME);
                    float price = context.values().require(PRICE);
                    createLot(context, name, price);
                }),
                DialogFooter.Button.close(Component.text("Cancel"))
        ))
        .show(player);
```

Важно:

- `UiDocument` сам находит `NativeInputNode` в дереве, резервирует высоту и
  подключает inputs к `DialogSpec`;
- при наличии native inputs и отсутствии явного footer документ автоматически
  добавляет кнопку закрытия через `MultiAction`;
- если нужны свои submit/cancel кнопки, используй
  `nativeActions(columns, List.of(...))`, а не обычный `footer(...)`;
- `fallbackBody` стоит заполнять: без ресурспака нативные поля останутся, а
  пиксельный слой будет заменён fallback-телом.

---

## 15. Заголовок, footer и fallback

Основные опции `UiDocument.Builder`:

```java
ui.document()
        .root(root)
        .title(Component.text("Fallback title"))     // заголовок без ресурспака
        .externalTitle(Component.text("Window title"))
        .fallbackBody(DialogBody.plainMessage(Component.text("...")))
        .body(DialogBody.plainMessage(Component.text("Дополнительный body")))
        .input(DialogInputSpec.text(InputKey.text("x"), Component.text("X")))
        .closeLabel(Component.text("Close"))
        .footer(DialogFooter.notice(null))
        .canCloseWithEscape(true)
        .pause(false)
        .afterAction(DialogBase.DialogAfterAction.NONE)
        .owner(plugin)
        .show(player);
```

Правила:

- `title(...)` — fallback-заголовок, а не заголовок пиксельной панели.
  Заголовок на панели рисуй через `Ui.header(...)`.
- Обычный пиксельный экран по умолчанию получает нативную кнопку закрытия.
- Если весь footer нарисован пиксельными кнопками, отключи нативный footer:
  `.footer(DialogFooter.notice(null))` и добавь свою кнопку закрытия.
- `afterAction` по умолчанию `NONE` — это нужно для перерисовки без закрытия.
- `DialogFooter` поддерживает `notice`, `confirmation`, `multiAction`, `dialogList`
  и `serverLinks`; для декларативных экранов обычно достаточно `notice` или
  `nativeActions`.
- `fallbackBody`/`title` обязательны, если меню должно быть понятным без
  ресурспака.
- `DialogRegistry` — только для статических диалогов без canvas и session-кнопок.

---

## 16. Ресурспак и кастомные ассеты

SonarUI сам генерирует пак и (при установленном SonarPacks) регистрирует его
в центральном SonarPacks. **Не отправляй `ResourcePackRequest` и не поднимай
свой HTTP-сервер в плагине-потребителе.**

Для стандартных иконок используй атласы Minecraft:

```java
ObjectIcon.atlas(Key.key("minecraft", "item/compass"))
ObjectIcon.atlas(Key.key("minecraft", "block/grass_block_side"))
```

Для собственных спрайтов/панелей:

```java
ui.registerSprite(Key.key("myplugin", "ui/coin"), coinImage);
ui.registerNineSlice(Key.key("myplugin", "ui/custom_panel"), image, 2, 2, 2, 2);
```

После регистрации ассетов пересобери пак:

```text
/sonarui pack
```

или перезагрузи конфигурацию:

```text
/sonarui reload
```

Используй зарегистрированный ключ в декларативном дереве:

```java
root.add(Ui.spriteText(Key.key("myplugin", "ui/coin"), Component.text("100")));
```

Не хардкодь пути к текстурам и не меняй `Panel`/`Card` вручную, если достаточно
`Ui.panel()` / `Ui.card()`.

---

## 17. Жизненный цикл и потоки

- Собирай и показывай документ в main thread.
- Данные из БД/файлов загружай асинхронно, затем возвращайся в main thread:

```java
CompletableFuture.supplyAsync(() -> repository.load(player.getUniqueId()))
        .thenAccept(data -> Bukkit.getScheduler().runTask(plugin, () -> {
            if (player.isOnline()) {
                openMenu(player, data);
            }
        }));
```

- Передавай `owner(plugin)` в `UiDocument`, чтобы библиотека корректно
  очищала сессии плагина.
- При выключении плагина не нужно вручную закрывать все диалоги, но можно
  вызвать `ui.sessions().clearOwner(plugin)`.
- Не блокируй main thread ожиданием ответа игрока.
- Не вызывай UI-код из async-потока без перехода в main thread.

---

## 18. Частые ошибки

| Ошибка | Как правильно |
|---|---|
| Рисовать панель через `PixelCanvas` и координаты | `Ui.panel()` / `Ui.card()` |
| Вручную считать отступы и ширину текста | `Size`, `Insets`, `TextNode` |
| Использовать `PixelListDialog` для нового меню | `UiDocument` + `Ui.paginator` |
| Делать кнопку из `Ui.card().add(Ui.text(...))` | `Ui.button(...)` |
| Хранить `Player` в статическом поле | `DialogClickContext#player()` |
| Не проверять права в обработчике | повторная проверка в `onClick` |
| Отправлять ресурспак вручную | SonarUI + SonarPacks |
| Шейдить `sonar-ui-lib` | `compileOnly` + `depend: [SonarUI]` |
| Менять уже показанный dialog вручную | пересобрать `UiDocument` |
| Забыть `owner(plugin)` | сессии не очистятся корректно |

---

## 19. Чеклист нового экрана

1. Получен `SonarUi` через `requireService()`.
2. Корень собран из `Ui.panel()`/`Ui.column()`.
3. Заголовок — через `Ui.header(...)`.
4. Список — `Ui.card()` + `Ui.row()`, без ручных координат.
5. Интерактив — `ButtonNode`, `ToggleNode`, `SliderNode`, `CycleNode`.
6. Значения — через `InputKey`/`DialogValues`.
7. Пагинация — `Ui.paginator(...)` и пересборка с `context.values()`.
8. Для ввода с клавиатуры — `Ui.nativeText(...)` и `nativeActions(...)`.
9. Передан `viewer(player)` и `owner(plugin)`.
10. Заданы `title` и `fallbackBody` для работы без ресурспака.
11. Права перепроверяются внутри `onClick`.
12. Нет ручных `x/y`, `PixelCanvas` и `sendResourcePacks`.
