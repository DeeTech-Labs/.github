<p align="center">
  <img src="https://raw.githubusercontent.com/DeeTech-Labs/.github/main/profile/assets/deetech-hero.ru.svg" width="1000" alt="DeeTech Labs: инструменты для дисплеев и устройств">
</p>

<p align="center">
  <a href="https://flint.deetech.ru/"><strong>Открыть сайт FlinT</strong></a> ·
  <a href="#pixelstudio">PixelStudio</a> ·
  <a href="https://github.com/DeeTech-Labs/.github/blob/main/docs/en/README.md">English</a>
</p>

DeeTech Labs делает устройства FlinT и инструменты для работы с небольшими дисплеями: от подготовки графики до запуска приложений на устройстве.

## FlinT Spark

Первые настольные часы семейства FlinT: ESP32-S3, цветной экран ST7789 и сменные циферблаты. Spark работает под управлением FlinT OS. Приложения, оформление и языки устанавливаются пакетами Ignite без пересборки прошивки.

| Часть экосистемы | За что отвечает |
| --- | --- |
| [FlinT OS](https://github.com/DeeTech-Labs/FlinT-OS) | Ведёт время, управляет экраном и запускает пакеты Ignite на устройстве. |
| [Flint Flare](https://github.com/DeeTech-Labs/Flint-Flare) | Подключается по USB или Bluetooth LE, синхронизирует время, управляет пакетами и разрешениями. |
| [Flint IgniteSDK](https://github.com/DeeTech-Labs/Flint-IgniteSDK) | Собирает и проверяет пакеты `.ignit`. Общая среда исполнения используется в прошивке и в предпросмотре Flare. |
| [FlinT Web](https://github.com/DeeTech-Labs/FlinT-Web) | Обзор продуктов, демонстрация Spark в браузере и журналы изменений. |

**Хочу попробовать.** [Посмотреть Spark](https://flint.deetech.ru/spark.html), [настроить подключение во Flare](https://github.com/DeeTech-Labs/Flint-Flare/blob/main/docs/ru/USER-GUIDE.md) или запустить [симулятор без платы](https://flint.deetech.ru/flare.html#simulator).

**Хочу собрать или разработать.** [Схема Spark](https://github.com/DeeTech-Labs/FlinT-OS/blob/main/docs/ru/hardware/spark-s3-supermini.md) · [Сборка FlinT OS](https://github.com/DeeTech-Labs/FlinT-OS/blob/main/docs/ru/getting-started/building.md) · [Первое приложение Ignite](https://github.com/DeeTech-Labs/Flint-IgniteSDK/blob/main/docs/ru/APP-QUICKSTART.md)

> FlinT развивается. Перед сборкой и установкой сверяйте требования и ограничения в документации проекта.

## PixelStudio

Десктопная студия для подготовки графики под OLED, TFT и E-paper. Масштабируйте и обрабатывайте изображения, проверяйте палитру в предпросмотре и экспортируйте ресурсы: C/C++-массивы, бинарные данные и спрайт-атласы.

**[Репозиторий](https://github.com/DeeTech-Labs/PixelStudio)** · [Выпуски](https://github.com/DeeTech-Labs/PixelStudio/releases) · [Сборка](https://github.com/DeeTech-Labs/PixelStudio/blob/main/docs/building.md) · [Скриншот](https://github.com/DeeTech-Labs/PixelStudio/blob/main/docs/screenshots/workspace.png)

## Сообщество

Сообщайте об ошибках и предлагайте улучшения в репозитории нужного проекта. Перед отправкой PR прочитайте его README и руководство для участников, если оно есть. Об уязвимостях сообщайте приватно через вкладку Security или по инструкции в `SECURITY.md`.

Участники: [FlinT OS](https://github.com/DeeTech-Labs/FlinT-OS/graphs/contributors) · [Flare](https://github.com/DeeTech-Labs/Flint-Flare/graphs/contributors) · [IgniteSDK](https://github.com/DeeTech-Labs/Flint-IgniteSDK/graphs/contributors) · [Web](https://github.com/DeeTech-Labs/FlinT-Web/graphs/contributors) · [PixelStudio](https://github.com/DeeTech-Labs/PixelStudio/graphs/contributors)
