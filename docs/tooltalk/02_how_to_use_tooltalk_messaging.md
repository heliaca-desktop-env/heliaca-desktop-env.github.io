# 02. Как се използва ToolTalk Messaging

## Подготовка на приложението за ToolTalk

За да може едно приложение да използва ToolTalk Messaging в CDE, то трябва да бъде модифицирано да използва ToolTalk API и **Messaging Toolkit**.

### Основни стъпки при разработване:

1. **Включване на заглавните файлове:** `#include <Tt/tt_c.h>` и `#include <Tt/tttk.h>`.
2. **Създаване на Ptype файл:** Дефиниране на типа на процеса (`ptype`) и неговите сигнатури (signatures).
3. **Компилиране на Ptype:** Използване на компилатора `tt_type_comp`.
4. **Инициализация при стартиране:** Извикване на `ttdt_open()` или `tt_open()`.
5. **Присъединяване към сесия:** `ttdt_session_join()`.
6. **Обработка на съобщения:** Интеграция с Xt Event Loop или извикване на `tttk_message_receive()`.

---

## Дефиниране на Process Type (Ptype)

Файлът с дефиниция на ptype определя какви съобщения очаква приложението и как ToolTalk да го стартира при нужда.

### Пример за Ptype дефиниция:

```c
ptype DT_CoEd {
    start "CoEd";
    handle:
        // Редактиране на текстови документи
        session Edit(inout ISO_Latin_1 contents) => start opnum = 101;
        session Display(in ISO_Latin_1 contents) => start opnum = 1;
};
```

### Използване на `tt_type_comp`

За да инсталирате ptype дефиницията в базата данни с типове на ToolTalk:

```bash
# Извличане на съществуващи ptypes
tt_type_comp -d user|system|network -P

# Компилиране и инсталиране на нов ptype файл
tt_type_comp my_application.ptype
```

---

## Жизнен цикъл на ToolTalk приложение

```mermaid
stateDiagram-v2
    [*] --> Uninitialized: Стартиране на процеса
    Uninitialized --> Initialized: ttdt_open()
    Initialized --> SessionJoined: ttdt_session_join()
    SessionJoined --> Listening: ttdt_message_accept() / ttdt_file_join()
    
    state Listening {
        [*] --> WaitingForEvents
        WaitingForEvents --> ProcessingMessage: Получаване на съобщение
        ProcessingMessage --> Replying: Успешна обработка (ttmedia_load_reply / tt_message_reply)
        ProcessingMessage --> Failing: Грешка (tttk_message_fail)
        Replying --> WaitingForEvents
        Failing --> WaitingForEvents
    }

    Listening --> SessionLeft: ttdt_session_quit()
    SessionLeft --> Closed: ttdt_close()
    Closed --> [*]
```

---

## Задачи за Редакторски Приложения (Editor Applications)

Редакторските приложения в CDE трябва да изпълняват специфични задачи:
- **Обработка на Start String:** Обработка на съобщението, което е стартирало приложението.
- **Регистрация на Media Callbacks:** Прихващане на заявки за зареждане (`TTME_EDIT`, `TTME_DISPLAY`, `TTME_COMPOSE`).
- **Синхронизация на файлове:** Обработка на съобщения за модификация (`TTDT_MODIFIED`, `TTDT_SAVE`, `TTDT_REVERT`).
