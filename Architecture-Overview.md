# Technology Stack
## Backend
Python
### Notable Libraries
AsyncIO for Backend
WxPython for GUI
## Frontend Framework
Vue.js
### Notable Libraries

# Technical Goals
## Профили и темы
В чатике есть профили, которые должны менять все возможные настройки в чатах, и каждая тема может быть доступна в каждом профиле.

Профиль это набор настроек, уникальный для каждого профиля и темы.
Тема это html/css/js набор файлов, написанный на любом фреймворке (для будущих расширений), общаюшийся с чатиком через API, и читающий сообщения через Websocket'ы.

Пример URL'ов:
```
API для каждого профиля:
GET lalkachat/api/get_window_theme/{window}/{profile} <- получить данные для CSS манипуляций для окна window
GET lalkachat/profile/{profile}/window/{window} <- index.html для window с нужной темой.
GET lalkachat/api/get_profile_name <- получение текущего активного профиля.

Реальные примеры:
Profile - Default
Window - [OBS/GUI]

lalkachat/profile/default/window/obs <- выдаст текущую тему для профиля Default и окна OBS
lalkachat/profile/default/window/gui <- выдаст текущую тему для профиля Default и окна GUI

lalkachat/ <- выдаст текущую тему для активного профиля и для первого окна
```

## Модули
Каждый модуль можно включать/выключать, для каждого профиля свои настройки.


