# SBX для LG webOS / SBX for LG webOS TV

**SBX — бесплатный каталог фильмов и сериалов для телевизоров LG с webOS.** Управление обычным пультом, просмотр через онлайн-плееры и торренты прямо на телевизоре.

SBX is a free film and series catalogue for LG webOS TVs, made for the remote control.

**[Скачать пакет 1.1.1 / Download the package](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.1_all.ipk)**

## Скриншоты / Screenshots

![Главная, HBO, Netflix и меню](SBX-webOS-1-home.jpg)

![Карточка, запуск торрента, список раздач и плеер](SBX-webOS-2-play.jpg)

![Поддержка](SBX-webOS-3-support.jpg)

## Что умеет / Features

- Каталог: популярное, новинки, ТОП-100, фильмы, сериалы, мультфильмы, аниме.
- Отдельные разделы студий: Netflix, HBO, Apple TV+, Prime Video, Disney, Nickelodeon, Hulu и другие.
- Карточка с описанием, оценками, актёрами, качеством и похожими фильмами.
- Просмотр в онлайн-плеерах партнёров: Vibix, 9 Peso, CDN VideoHub, VideoSeed, VeoVeo, Kodik. Список зависит от фильма и модели телевизора: чем новее телевизор, тем он длиннее.
- Торренты играют прямо на телевизоре через собственный движок SBX, без компьютера и флешки. Можно подключить и свой TorrServer.
- В сериалах выбирается нужная серия. Просмотр продолжается с места остановки, есть перемотка, переключение озвучки и следующая серия.
- Поиск, избранное, русский и украинский языки.
- Раздел «Поддержка»: сообщить о проблеме одним нажатием или написать в Telegram.

## Какие телевизоры подходят / Supported TVs

| webOS | Год / Year | Что работает / What works |
| --- | --- | --- |
| 3.x | 2016–2017 | Каталог и торренты. Онлайн-плееры не поддерживаются браузером телевизора |
| 4.x–6.x | 2018–2021 | То же, плюс большинство онлайн-плееров |
| 22 и новее / and newer | 2022+ | Всё, включая CDN VideoHub; VeoVeo — на самых новых |

Версия 1.1.0 проверена на эмуляторе LG webOS TV 3.0 и в современном браузере. На телевизорах LG она ещё не проверялась, таблица составлена по возможностям их браузеров. В 1.1.1 движок торрентов повторно спрашивает раздающих, которые не ответили сразу: редкие раздачи запускаются надёжнее. Напишите в [Issues](https://github.com/wildcatprintt-stack/SBX-webOS/issues), как работает на вашей модели.

Version 1.1.0 was checked on the LG webOS TV 3.0 emulator and in a modern browser, not yet on a real LG TV. Reports are welcome.

## Как установить / Installation

### Способ 1. Прямо с телевизора через интернет, без компьютера и режима разработчика

- **Media Station X.** Установите её из LG Content Store, откройте **Settings → Start Parameter → Setup**, введите `skino.art` и перезапустите приложение. SBX откроется в нём.
- **Браузер телевизора.** Откройте адрес `skino.art/app/?tv=1` и добавьте его в закладки.

Это тот же каталог и те же онлайн-плееры. Движка SBX в этом способе нет, поэтому для торрентов нужен TorrServer на телевизоре, приставке или компьютере.

### Способ 2. Homebrew Channel, тоже с телевизора

Если на телевизоре уже есть [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel), откройте в нём **Settings → Add repository** и введите адрес:

```
https://raw.githubusercontent.com/wildcatprintt-stack/SBX-webOS/main/apps.json
```

В списке появится **SBX**, нажмите **Install**. Обновления придут так же.

### Способ 3. Файл `.ipk` с компьютера

1. Установите на телевизоре из LG Content Store приложение **Developer Mode**, войдите с учётной записью LG Developer и включите **Dev Mode Status** и **Key Server**.
2. На компьютере установите [webOS Dev Manager](https://github.com/webosbrew/dev-manager-desktop) и добавьте в нём телевизор. Компьютер и телевизор должны быть в одной сети.
3. Скачайте [com.streamboxkino.tv_1.1.1_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.1_all.ipk) и установите его в разделе приложений.
4. Откройте **SBX** на телевизоре.

То же из командной строки (LG webOS CLI), если телевизор добавлен под именем `tv`:

```
ares-install -d tv com.streamboxkino.tv_1.1.1_all.ipk
ares-launch -d tv com.streamboxkino.tv
```

Режим разработчика LG действует ограниченное время. Продлевайте его в приложении Developer Mode, иначе телевизор удалит установленные приложения.

Скачать `.ipk` браузером телевизора и установить его там нельзя: LG этого не разрешает.

| | Компьютер | Режим разработчика | Торренты через движок SBX |
| --- | --- | --- | --- |
| 1. Media Station X или браузер | не нужен | не нужен | нет, через TorrServer |
| 2. Homebrew Channel | не нужен | нужен уже установленный Homebrew Channel | да |
| 3. Файл `.ipk` | нужен | нужен | да |

Способ 2 подготовлен по формату Homebrew Channel, на телевизоре ещё не проверен.

Каталог обновляется сам, переустанавливать пакет ради новых разделов не нужно.

## Распространение / Redistribution

Пакет можно свободно использовать и выкладывать на других сайтах и форумах без изменений, со ссылкой на этот репозиторий.

You may use this package and share it unmodified on other sites and forums with a link to this repository.

## Проверка файла / Checksum

SHA-256: `13cbf285f9ea64a4f6d1d42c7fb8a1f48faa875029edc9b4b1ec2516b88ff824`

## Поддержать проект / Donate

SBX бесплатный. Помочь развитию можно на странице [skino.art/app/?donate=1](https://skino.art/app/?donate=1).

## Другие проекты SBX

- [SBX для Android и Android TV](https://github.com/wildcatprintt-stack/SBX)
- [SBX Store](https://github.com/wildcatprintt-stack/SBX-Store)
- [SBX Engine](https://github.com/wildcatprintt-stack/SBX-Engine)
