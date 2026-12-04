# BlockLens

Офлайн-просмотрщик схем Minecraft Java Edition для Windows. Открывает постройки в 3D, позволяет вращать, приближать, смотреть по слоям и закреплять схемы в локальной библиотеке.

![Скриншот BlockLens](docs/screenshot.png)

## Сборка

Нужны Windows x64, Rust stable (MSVC), Microsoft C++ Build Tools, WebView2 Runtime и Node.js для тестов.

```powershell
cargo build --locked --release
node --test
./target/release/blocklens.exe
```

При сборке GNU рядом с EXE может потребоваться x64 `WebView2Loader.dll`.

## Использование

Откройте или перетащите `.litematic`, `.schematic`, `.schem`, Java NBT или ZIP со схемами. Левое перетаскивание вращает, правое сдвигает, колёсико меняет масштаб. Звёздочка закрепляет схему в библиотеке. Встроенный режим отображает блоки упрощённо.

Оболочка Windows написана на Rust с Wry и Tao. Rust/WebAssembly распаковывает палитры Litematica. Интерфейс работает на HTML, CSS и JavaScript с Three.js.

### Локальные текстуры

Для текстур и моделей из вашей копии Minecraft используйте PowerShell 7 и JAR установленного клиента.

```powershell
pwsh -File scripts/New-BlockAssets.ps1 -ClientJar "C:/path/to/client.jar" -Output "target/release/assets/block-assets.js"
```

Для русских названий укажите `-RussianLanguage "C:/path/to/ru_ru.json"`. Сгенерированный атлас используется локально при следующем запуске.

## Лицензия

Apache-2.0. Лицензии Three.js и JSZip находятся в каталоге `vendor`. Игровые файлы в репозиторий не входят.

Это независимый инструмент сообщества. Mojang и Microsoft не владеют им и не поддерживают его.
