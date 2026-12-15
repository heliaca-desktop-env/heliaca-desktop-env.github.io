# 06. Демонстрационно Приложение CoEd и Кодни Примери

## Общ Преглед на CoEd (CoEditor)

Приложението **CoEd** е демонстрационен съвместен графичен текстови редактор за CDE, който илюстрира практическата интеграция на ToolTalk Messaging Toolkit.

Основните файлове на CoEd са:
- **`CoEd.C`** – Главен модул, съдържащ `main()`, инициализация с `ttdt_open()`, декларация на ptype с `ttmedia_ptype_declare()` и цикъл за обработка на събития.
- **`CoEditor.C`** – Класът на редактора, съдържащ callbacks за обработка на договори (`_contractCB_`), обработка на файлови събития (`_fileCB_`) и медийно зареждане (`_mediaLoadMsgCB_`).

---

## Архитектура на CoEd и Връзка между Callbacks

```mermaid
sequenceDiagram
    autonumber
    participant Main as CoEd Main Process
    participant TT as ToolTalk Service
    participant CoEdInst as CoEditor Instance
    participant OtherApp as Друго CDE Приложение

    Main->>TT: ttdt_open() & ttmedia_ptype_declare("DT_CoEd", ...)
    TT-->>Main: Процесът е готов
    
    Note over OtherApp, TT: Друго приложение изпраща заявка Edit
    OtherApp->>TT: ttmedia_load(TTME_EDIT, "ISO_Latin_1", contents)
    TT->>CoEdInst: Вика loadISOLatin1_ Callback
    CoEdInst->>TT: ttdt_session_join() & ttdt_message_accept()
    
    Note over CoEdInst: Пользователят редактира текста
    
    CoEdInst->>TT: ttmedia_load_reply(edited_contents)
    TT->>OtherApp: Връща редактирания съдържание
```

---

## Алгоритъм за Файлов Callback (`Ttdt_file_cb`)

Примерният алгоритъм обработва известия за промяна на файла от други редактори:

```cpp
Tt_message myFileCB(Tt_message msg, Tttk_op op, char *pathname, int trust, int isMe) {
    tt_free(pathname);
    Tt_status status = TT_OK;

    switch (op) {
        case TTDT_MODIFIED:
            if (_modifiedByMe && !isMe) {
                // Друг редактор променя файла едновременно!
            } else {
                _modifiedByOther = 1;
                // Запитване на потребителя за потвърждение при следваща промяна
            }
            break;
        case TTDT_GET_MODIFIED:
            tt_message_arg_ival_set(msg, 1, _modifiedByMe);
            tt_message_reply(msg);
            break;
        case TTDT_SAVE:
            status = mySave(trust);
            if (status == TT_OK) tt_message_reply(msg);
            else tttk_message_fail(msg, status, 0, 0);
            break;
        case TTDT_REVERT:
            status = myRevert();
            if (status == TT_OK) tt_message_reply(msg);
            else tttk_message_fail(msg, status, 0, 0);
            break;
    }
    return 0;
}
```

---

## Пример за Медийна Сигнатура в Ptype (Media Ptype Signature)

```c
ptype Acme_Calc {
    start "acalc";
    handle:
        // Демонстрация на сигнатури за Display, Edit и Compose
        session Display(in Acme_Sheet contents) => start opnum = 1;
        session Edit(inout Acme_Sheet contents) => start opnum = 101;
        session Edit(out Acme_Sheet contents) => start opnum = 201;
};
```
