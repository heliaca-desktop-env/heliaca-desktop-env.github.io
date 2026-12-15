# 01. Въведение в ToolTalk Service

## Какво представлява ToolTalk Service?

**ToolTalk service** е гъвкава услуга за съобщения (messaging service), която позволява на приложения да комуникират помежду си, без да знаят за конкретната имплантация или вътрешна структура на останалите инструменти.

Приложенията изпращат съобщения под формата на **Request** (заявки за действие) или **Notice** (уведомления за настъпили събития). ToolTalk се грижи за намиране на подходящите получатели и доставяне на съобщенията.

---

## Проблеми, които ToolTalk решава

1. **Декуплиране на приложенията (Decoupling):** Инструментите не се викат директно с аргументи от командния ред или твърдо кодирани sockets/RPC повикания.
2. **Прозрачно стартиране (Auto-starting):** Ако получателят на съобщение от тип Request не работи в момента, ToolTalk автоматично го стартира според дефинирания `ptype`.
3. **Гъвкава адресация:** Изпращане на съобщения по тип процес (Process-oriented) или по обект (Object-oriented).

---

## Разпределение на съобщенията (Message Distribution)

ToolTalk поддържа два основни модела на адресация:

1. **Process-Oriented Messages:** Съобщенията са адресирани до конкретен процес (`procid`) или до специфичен тип процес (`ptype`).
2. **Object-Oriented Messages:** Съобщенията са адресирани до конкретни обекти (`objid`), поддържани от приложенията.

### Сравнение между Handle и Observe

- **Handler (Обработчик):** Точно **едно** приложение поема отговорността да изпълни заявка (Request) и да върне отговор.
- **Observer (Наблюдател):** Множество приложения могат да наблюдават съобщението (Notices или Requests) без да променят състоянието му или да спират изпълнението.

---

## Диаграма на потока на съобщенията (ToolTalk Message Flow)

```mermaid
sequenceDiagram
    autonumber
    participant Sender as Изпращащо Приложение
    participant TT as ToolTalk Service (ttsession)
    participant Handler as Получател (Handler)
    participant Observer as Наблюдател (Observer)

    Sender->>TT: tt_message_send(msg)
    Note over TT: Сравняване на съобщението<br/>с регистрирани шаблони (Patterns)
    TT-->>Observer: Доставя копие (Observe)
    TT->>Handler: Доставя съобщението (Handle)
    Note over Handler: Изпълнява операцията
    Handler->>TT: tt_message_reply(msg)
    TT->>Sender: Доставя отговора (Reply)
```

---

## Компоненти на съобщението в ToolTalk

Всяко ToolTalk съобщение съдържа:
- **Class:** `TT_NOTICE` (уведомление) или `TT_REQUEST` (заявка).
- **Scope:** `TT_SESSION` (в рамките на сесията), `TT_FILE` (свързано с даден файл), или `TT_BOTH`.
- **Address:** `TT_PROCEDURE` (по процедура/операция) или `TT_HANDLER` (директно до конкретен процес).
- **Op (Operation):** Името на операцията (напр. `Display`, `Edit`, `Save`, `Get_Modified`).
- **Arguments:** Аргументи с посока (`TT_IN`, `TT_OUT`, `TT_INOUT`) и стойности.
