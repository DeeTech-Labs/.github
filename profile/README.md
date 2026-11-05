<p align="center">
  <img src="https://raw.githubusercontent.com/DeeTech-Labs/.github/main/profile/assets/deetech-hero.ru.svg" alt="DeeTech Labs — инструменты для дисплеев и устройств" width="1280"/>
</p>

<p align="center">
  <a href="#pixelstudio">PixelStudio</a> &nbsp; · &nbsp; <a href="#flint">FlinT</a> &nbsp; · &nbsp; <a href="#сообщество">Сообщество</a> &nbsp; · &nbsp;
  <a href="https://flint.deetech.ru/">Сайт FlinT</a> &nbsp; · &nbsp;
  <a href="https://github.com/DeeTech-Labs/.github/blob/main/docs/en/README.md">English version</a>
</p>

---

**DeeTech Labs** — инструменты для embedded-разработки и экосистема устройств **FlinT**. Создаём приложения для подготовки графики, прошивку, инструменты разработчика и компаньон для работы с устройством.

## PixelStudio

### От изображения — к ресурсу прошивки

Десктопная студия для подготовки графики под OLED, TFT и E-paper: настройте изображение, проверьте результат в превью и экспортируйте ресурс для микроконтроллера.

- **Подготовка изображения:** масштабирование, кадрирование, фильтры и дизеринг.
- **Форматы дисплея:** монохромный 1-bpp, RGB565 и индексированные палитры.
- **Экспорт:** массивы C/C++, бинарные данные, пакетная обработка и спрайт-атласы.
- **Рабочая среда:** проекты, сессии и русский/английский интерфейс.

C++ · Qt Quick · CMake. Готовый установщик — для Windows x64.

**[Репозиторий](https://github.com/DeeTech-Labs/PixelStudio)** &nbsp; · &nbsp; [Скачать](https://github.com/DeeTech-Labs/PixelStudio/releases) &nbsp; · &nbsp; [Сборка](https://github.com/DeeTech-Labs/PixelStudio/blob/main/docs/building.md)

<p align="center">
  <a href="https://github.com/DeeTech-Labs/PixelStudio">
    <img src="https://raw.githubusercontent.com/DeeTech-Labs/PixelStudio/main/docs/screenshots/workspace.png" alt="PixelStudio — рабочая область, превью и экспорт графики" width="1000"/>
  </a>
</p>

---

## FlinT

### Устройство, приложения и инструменты — одна экосистема

**FlinT Spark** — первое устройство семейства: настольные часы на ESP32-S3 с дисплеем ST7789. Прошивка, компаньон и SDK развиваются вместе; приложения и оформление устанавливаются пакетами **Ignite**.

#### FlinT OS · прошивка устройства

Время, хранилище, разрешения приложений, установка пакетов и восстановление. Заводские и пользовательские приложения работают через общий Runtime; новые циферблаты, темы, языки и ресурсы устанавливаются без изменения исходников прошивки.

**[FlinT-OS →](https://github.com/DeeTech-Labs/FlinT-OS)** &nbsp; C++20 · ESP-IDF · ESP32-S3

#### Flint Flare · компаньон на компьютере

Подключение по USB и Bluetooth LE, синхронизация времени и работа с устройством. **Ignite Hub** управляет пакетами и разрешениями, **Studio** собирает проекты, **Preview** и локальный симулятор помогают проверять результат.

**[Flint-Flare →](https://github.com/DeeTech-Labs/Flint-Flare)** &nbsp; C++20 · Qt Quick · USB / BLE

#### Flint IgniteSDK · платформа разработчика

Общие Core и Runtime для OS, Flare и симулятора, публичные API, формат Ignite, компилятор и валидатор пакетов. Приложения используют ограниченный Lua Runtime; OS и Flare подключают SDK как закреплённый Git-подмодуль.

**[Flint-IgniteSDK →](https://github.com/DeeTech-Labs/Flint-IgniteSDK)** &nbsp; C++20 · Lua · Python

#### FlinT Web · сайт экосистемы

Обзор Spark, OS и Flare, ссылки на проекты и история выпусков.

**[Открыть сайт →](https://flint.deetech.ru/)** &nbsp; · &nbsp; [FlinT-Web](https://github.com/DeeTech-Labs/FlinT-Web)

> FlinT находится в активной разработке. Поддерживаемые платформы, текущие ограничения, инструкции и лицензии указаны в README каждого проекта.

---

## Сообщество

Спасибо всем, кто помогает DeeTech Labs: пишет код, тестирует устройства и приложения, сообщает об ошибках, предлагает идеи, улучшает документацию и переводы.

- **Нашли ошибку?** Создайте issue в репозитории соответствующего проекта и опишите шаги воспроизведения.
- **Хотите помочь?** Начните с README и руководства `CONTRIBUTING.md`, если оно есть в проекте. Небольшие, понятные pull request'ы проще проверить.
- **Нашли уязвимость?** Используйте приватную отправку через вкладку **Security**, если она доступна, или следуйте `SECURITY.md` проекта.

[Участники PixelStudio](https://github.com/DeeTech-Labs/PixelStudio/graphs/contributors) &nbsp; · &nbsp; [FlinT OS](https://github.com/DeeTech-Labs/FlinT-OS/graphs/contributors) &nbsp; · &nbsp; [Flint Flare](https://github.com/DeeTech-Labs/Flint-Flare/graphs/contributors) &nbsp; · &nbsp; [IgniteSDK](https://github.com/DeeTech-Labs/Flint-IgniteSDK/graphs/contributors) &nbsp; · &nbsp; [FlinT Web](https://github.com/DeeTech-Labs/FlinT-Web/graphs/contributors)

<p align="center"><sub>DeeTech Labs · Embedded, desktop и инструменты разработчика</sub></p>
