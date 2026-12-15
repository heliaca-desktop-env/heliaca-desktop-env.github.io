# 05. Справочник на Messaging Toolkit API

## Преглед на Messaging Toolkit

ToolTalk Messaging Toolkit предлага API от по-високо ниво в сравнение с базовото ToolTalk API. Той съдържа функции с префикси:
- **`ttdt_*`** – Desktop Utility & File-scoping функции.
- **`ttmedia_*`** – Media Exchange (документи, графики, медия) функции.
- **`tttk_*`** – Helper & ToolTalk Toolkit полезни функции.

---

## Основни API Функции

### Таблица с ключови функции от Messaging Toolkit

| Функция | Префикс | Описание |
| :--- | :--- | :--- |
| `ttdt_open` | `ttdt` | Инициализира ToolTalk комуникационна точка и връща `procid`. |
| `ttdt_close` | `ttdt` | Унищожава ToolTalk комуникационна точка. |
| `ttdt_session_join` | `ttdt` | Присъединява се към сесия и регистрира стандартни десктоп обработки. |
| `ttdt_session_quit` | `ttdt` | Напуска сесията и премахва регистрираните шаблони. |
| `ttdt_file_join` | `ttdt` | Регистрира наблюдение на събития върху посочен файл (`Created`, `Deleted`, `Saved`, etc.). |
| `ttdt_file_event` | `ttdt` | Огласява настъпило събитие за файл към останалите клиенти. |
| `ttdt_Save` | `ttdt` | Запраща заявка към друг клиент да запази модифицирания файл. |
| `ttdt_Revert` | `ttdt` | Запраща заявка за връщане на последната запазена версия на файла. |
| `ttmedia_load` | `ttmedia` | Изпраща Media Exchange заявка за показване (`Display`), редактиране (`Edit`) или композиране (`Compose`). |
| `ttmedia_ptype_declare` | `ttmedia` | Декларира ptype за медиен редактор и задава callbacks. |
| `tttk_message_create` | `tttk` | Създава стандартно съобщение, наследяващо `ENV_` контекста. |
| `tttk_message_fail` | `tttk` | Отбелязва съобщение като провалено (`TT_FAILED`) и освобождава ресурси. |

---

## Диаграма на стандартните съобщения при `ttdt_session_join`

```mermaid
graph TD
    Client[Client Application] -->|ttdt_session_join| SessionManager[ToolTalk Session]
    
    subgraph TransparentHandlers ["Автоматично обработвани съобщения"]
        Env["Get_Environment / Set_Environment"]
        Loc["Get_Locale / Set_Locale"]
        Sys["Get_Sysinfo / Signal"]
        Geom["Get_Geometry / Set_Geometry (при Xt Widget)"]
    end

    subgraph CallbackHandlers ["Препращани към Callback (ако е подаден)"]
        Pause["Pause / Resume"]
        Quit["Quit"]
        Status["Get_Status"]
        Cmd["Do_Command"]
    end

    SessionManager --> TransparentHandlers
    SessionManager --> CallbackHandlers
```

---

## Кодове за грешки (Possible Error Returns)

Стандартни грешки, връщани от функциите на Messaging Toolkit:

- **`TT_ERR_NOMP`** – Сървърният процес `ttsession` не е достъпен или услугата не е инсталирана правилно.
- **`TT_ERR_PROCID`** – Идентификаторът на процеса е невалиден или остарял.
- **`TT_ERR_OVERFLOW`** – Превишен е максималният брой активни съобщения (2000).
- **`TT_DESKTOP_ETIMEDOUT`** – Заявката е изтекла по време (timeout) без отговор.
- **`TT_DESKTOP_ENOTSUP`** – Операцията не се поддържа от съответния Widget или клиент.
