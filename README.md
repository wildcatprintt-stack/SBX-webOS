# SBX для LG webOS / SBX for LG webOS TV

**SBX — бесплатный каталог фильмов и сериалов для телевизоров LG с webOS.** Управление обычным пультом, просмотр через онлайн-плееры и торренты прямо на телевизоре.

SBX is a free film and series catalogue for LG webOS TVs, made for the remote control.

**[Скачать SBX 1.1.6 / Download SBX 1.1.6](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.6_all.ipk)** — webOS 3.0 и новее / and newer

## Новое в 1.1.6 / What is new

- Торренты прямо на телевизоре, без сервера и компьютера: встроенный движок SBX. Фильмы MP4 и MKV, перемотка пультом, пауза, выбор серии.
- После перемотки быстрее находит нужное место: если его нет ни у кого из подключённых, сразу ищет других раздающих.
- На старых телевизорах заранее загружает начало и конец файла, поэтому фильм запускается с первого раза.
- IPTV в меню: укажите адрес своего плейлиста M3U и смотрите каналы.
- Отметка «Смотрел» с вашей оценкой, избранное, фильмы любимого актёра, поиск с опечатками.
- У каталога три адреса: если один не отвечает, приложение само берёт следующий.

Установите пакет 1.1.6 поверх старого: настройки и избранное остаются.

*Torrents play on the TV itself with the built-in SBX engine (MP4 and MKV, seeking, pause, choice of an episode); after a jump it asks for other peers at once; older sets load the beginning and the end of a file first; IPTV with your own M3U playlist; "Watched" with your rating, favourites, films of an actor, search that forgives typos; three addresses of the catalogue. Install 1.1.6 over the old package.*

## Хотфикс 1.1.3 / Hotfix

- Экран запуска на языке телевизора: русский, украинский, английский или польский.
- Перед открытием каталога проверяются два адреса сайта.
- Если каталог не открылся, на экране написана причина и строка с кодом. Пришлите фото экрана с этим кодом в [Issues](https://github.com/wildcatprintt-stack/SBX-webOS/issues).

*The start screen speaks the language of the TV, two addresses of the site are tried, and when the catalogue does not open the screen says why and shows a code for a report.*

## Хотфикс 1.1.2 / Hotfix

Исправлено по отзыву с телевизора LG OLED65A26LA:

- **Vibix:** видео запускается кнопкой OK. Раньше нажатие терялось, если плеер ещё не загрузился.
- **Торренты через движок SBX:** появились кнопки паузы, перемотки на 30 секунд, предыдущей и следующей серии, озвучки и выхода. Они работают и со стрелок, и с указателя пульта Magic Remote. По полосе времени можно нажать, чтобы перейти к нужному месту.
- **VideoSeed, Vibix, VeoVeo и 9 Peso:** кнопки и надписи плееров стали примерно в полтора раза крупнее.
- На главной у выбранного фильма есть кнопки «Смотреть», «Торренты» и «В избранное».
- Пока плеер загружается, показан кадр из фильма, а не чёрный экран.

Эти исправления приходят сами и в уже установленную 1.1.0 или 1.1.1: достаточно закрыть SBX и открыть снова. Пакет 1.1.2 нужен для новой установки.

*Hotfix after a report from an LG OLED65A26LA: Vibix starts with OK, the torrent player has buttons for the arrows and the pointer, partner players are drawn larger. Installed 1.1.0 and 1.1.1 get these fixes after a restart of SBX.*

## Версии / Versions

| Версия / Version | Файл / File | SHA-256 |
| --- | --- | --- |
| **1.1.6** — новая / latest | [com.streamboxkino.tv_1.1.6_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.6_all.ipk) | `d08654a88bca386bdceacb1deb4d52c554fd33933d563c1b13f15eb80c5b54c6` |
| 1.1.3 — предыдущая / previous | [com.streamboxkino.tv_1.1.3_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.3_all.ipk) | `ccc9bcade0697c3e8aba02593148007cafc70904d30c335c7bed69f21fcb87f3` |
| 1.1.2 — предыдущая / previous | [com.streamboxkino.tv_1.1.2_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.2_all.ipk) | `c1b4a60d8043f8d4eb699ba82ccabfd47d6ef8582db50b6cf7a436d198d5c297` |
| 1.1.1 — предыдущая / previous | [com.streamboxkino.tv_1.1.1_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.1_all.ipk) | `13cbf285f9ea64a4f6d1d42c7fb8a1f48faa875029edc9b4b1ec2516b88ff824` |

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
- В сериалах выбирается нужная серия. Просмотр продолжается с места остановки, есть кнопки паузы, перемотки, озвучки и следующей серии.
- IPTV: каналы из вашего плейлиста M3U.
- Поиск с опечатками, избранное, отметка «Смотрел» с оценкой, фильмы актёра.
- Языки: русский, украинский, английский, польский.
- Раздел «Поддержка»: сообщить о проблеме одним нажатием или написать в Telegram.

## Какие телевизоры подходят / Supported TVs

| webOS | Год / Year | Что работает / What works |
| --- | --- | --- |
| 3.x | 2016–2017 | Каталог и торренты. Онлайн-плееры не поддерживаются браузером телевизора |
| 4.x–6.x | 2018–2021 | То же, плюс большинство онлайн-плееров |
| 22 и новее / and newer | 2022+ | Всё, включая CDN VideoHub; VeoVeo — на самых новых |

На настоящем телевизоре проверено пользователем: LG OLED65A26LA — пакет установился, торренты 4K с HDR10+ играют через движок SBX. Остальные строки таблицы составлены по возможностям браузеров LG. Напишите в [Issues](https://github.com/wildcatprintt-stack/SBX-webOS/issues), как работает на вашей модели.

Confirmed by a user on an LG OLED65A26LA: the package installs, 4K HDR10+ torrents play with the SBX engine. Reports are welcome.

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
3. Скачайте [com.streamboxkino.tv_1.1.6_all.ipk](https://github.com/wildcatprintt-stack/SBX-webOS/raw/main/com.streamboxkino.tv_1.1.6_all.ipk) и установите его в разделе приложений.
4. Откройте **SBX** на телевизоре.

То же из командной строки (LG webOS CLI), если телевизор добавлен под именем `tv`:

```
ares-install -d tv com.streamboxkino.tv_1.1.6_all.ipk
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

## Поддержать проект / Donate

SBX бесплатный. Помочь развитию можно на странице [skino.art/app/?donate=1](https://skino.art/app/?donate=1).

## Другие проекты SBX

- [SBX для Android и Android TV](https://github.com/wildcatprintt-stack/SBX)
- [SBX Store](https://github.com/wildcatprintt-stack/SBX-Store)
- [SBX Engine](https://github.com/wildcatprintt-stack/SBX-Engine)
