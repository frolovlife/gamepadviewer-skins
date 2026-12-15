# Ретро-скины геймпадов для GamepadViewer

<img width="100%" src="https://raw.githubusercontent.com/frolovlife/frolovlife/refs/heads/main/assets/projects/gamepadviewer-skins/social-preview_gamepadviewer-skins.png">

<p align="center"><a href="https://github.com/frolovlife/gamepadviewer-skins#retro-gamepad-skins-for-gamepadviewer"><img src="https://raw.githubusercontent.com/frolovlife/frolovlife/refs/heads/main/assets/flags/en.svg"> English</a> · <img src="https://raw.githubusercontent.com/frolovlife/frolovlife/refs/heads/main/assets/flags/ru.svg"> <b>Русский</b></p>

---

Кастомные скины различных контроллеров (ретро и некоторых новых) для сервиса [GamepadViewer](https://gamepadviewer.com/). Используй их для отображения нажатий кнопок контроллера на своих стримах.

Все скины прошли валидацию SVG 1.1.

<a href="https://validator.w3.org"><img src="https://www.w3.org/Icons/valid-svg11" alt="Valid SVG 1.1" height="31" width="88" /></a>

> [!IMPORTANT]
> GamepadViewer работает с контроллерами XInput. Работа с контроллерами DirectInput разработчиками не гарантируется.
>
> К сожалению GamepadViewer не поддерживает кнопки `LP`, `RP`, `L4`, и `R4`. Поэтому создать скин, поддерживающий их, невозможно.

Периодически я буду дорабатывать существующие скины и добавлять новые. Отметь этот репозиторий звёздочкой, чтобы не потерять его.

## 📺 Как использовать с OBS Studio, StreamLabs и т. д.

1. Выбери скин контроллера ([здесь](https://github.com/frolovlife/gamepadviewer-skins#-controller-skins)), который хочешь отобразить на стриме.
2. Скопируй ссылку для OBS Studio с привязкой (маппинг) или без неё, по необходимости.<br>*Некоторые контроллеры, например, 8BitDo M30, не имеют аналоговых стиков, но их крестовина выполняет функцию левого стика. Для корректной работы с такими контроллерами используй ссылку с привязкой левого стика к крестовине.*
3. Добавь источник браузера на сцену в OBS Studio:
    - Щёлкни правой кнопкой мыши `Sources` → `Add` → `Browser`.
    - Назови источник, как хочешь (например, «Геймпад»).
    - Вставь ранее скопированную ссылку в поле *URL* и нажми `OK`.
4. Отрегулируй размер и положение источника браузера по своему усмотрению.
> [!TIP]
> Все ссылки для OBS Studio предназначены для контроллера первого игрока. Чтобы отобразить контроллер второго, третьего или четвёртого игрока, замени в скопированной ссылке `p=1` на `p=2`, `p=3` или `p=4` соответственно.

## 🔧 Как использовать скины с генератором URL-адресов

1. Выбери скин контроллера ([здесь](https://github.com/frolovlife/gamepadviewer-skins#-controller-skins)), который хочешь отобразить на стриме.
2. Скопируй ссылку на CSS (Raw CSS file) этого скина.
3. Перейди в [генератор URL-адресов GamepadViewer](https://gamepadviewer.com/#generate).
4. Вставь скопированную ссылку в поле «Custom CSS URL».
5. Настрой параметры по своему усмотрению и скопируй сгенерированную ссылку для OBS Studio.
6. Вставь сгенерированную ссылку в поле URL источника браузера в OBS Studio и нажми `OK`.

---

*Этот проект не аффилирован, не ассоциирован, не уполномочен, не одобрен и каким-либо образом официально не связан с 8BitDo, Nintendo, Sega, SNK, NEC, Panasonic, Sanyo и т.д. Все названия продуктов, компаний и логотипы являются товарными знаками™ или зарегистрированными® товарными знаками их соответствующих владельцев.*
