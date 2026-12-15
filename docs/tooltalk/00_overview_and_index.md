# CDE ToolTalk Messaging Guide - Документация

## Преглед на документацията

Тази документация представлява пълно структурирано ръководство за **Common Desktop Environment (CDE) ToolTalk® Messaging Service**, базирано на официалното ръководство *CDE ToolTalk Messaging Overview* (802-6493).

ToolTalk е услуга за обмен на съобщения между приложения (inter-operability messaging service), позволяваща на независими CDE приложения да комуникират помежду си, да съгласуват действия и да споделят данни без директни зависимости.

---

## Структура на документационните файлове

Файловете са номерирани последователно с префикс за лесен преглед и организация:

1. **`00_overview_and_index.md`** - Общ преглед, индекс, цел и обхват на документацията.
2. **`01_introducing_tooltalk_service.md`** - Въведение в ToolTalk, архитектура, типове съобщения и адресация.
3. **`02_how_to_use_tooltalk_messaging.md`** - Разработване на ToolTalk приложения, дефиниране на ptypes, регистрация на шаблони и манипулация на съобщения.
4. **`03_ttsnoop_debugging.md`** - Работа с инструмента TTSnoop за дебъгване, изграждане и мониторинг на съобщения и шаблони.
5. **`04_tooltalk_tracing.md`** - Проследяване на съобщения с `tttrace`, опции на командата, настройки и състояния (edge, deliver, dispatch).
6. **`05_messaging_toolkit_api.md`** - Подробен справочник на Messaging Toolkit API (`ttdt_*`, `ttmedia_*`, `tttk_*`), таблици с грешки и стандартни интерфейси.
7. **`06_coed_demo_and_code_examples.md`** - Демонстрационното приложение CoEd (`CoEd.C`, `CoEditor.C`), алгоритми за Media Load Callbacks, File Callbacks и Ptype Signatures.
8. **`07_path_mapping_functions.md`** - Функции за конвертиране на мрежови и локални файлови пътища (`tt_host_netfile_file`, `tt_netfile_file`, `rpc.ttdbserverd`).

---

## Архитектура на документационната система

```mermaid
graph TD
    A[00_overview_and_index.md] --> B[01_introducing_tooltalk_service.md]
    A --> C[02_how_to_use_tooltalk_messaging.md]
    A --> D[03_ttsnoop_debugging.md]
    A --> E[04_tooltalk_tracing.md]
    A --> F[05_messaging_toolkit_api.md]
    A --> G[06_coed_demo_and_code_examples.md]
    A --> H[07_path_mapping_functions.md]

    subgraph "Основни концепции"
        B
        C
    end

    subgraph "Дебъгване и трасиране"
        D
        E
    end

    subgraph "API и Практическа реализация"
        F
        G
        H
    end
```

---

## Целева аудитория

Ръководството е предназначено за:
- Софтуерни инженери и разработчици на CDE / X11 / POSIX приложения.
- Системни архитекти, интегриращи десктоп инструменти (текстови редактори, графични среди, CASE съвместими системи).
- Системни администратори и поддръжка, трасиращи междупроцесна комуникация (IPC).

---

## Свързана документация

* **ToolTalk User's Guide** – Общо потребителско ръководство за ToolTalk service.
* **ToolTalk Reference Manual** – Пълен API справочник за основните ToolTalk функции.
* **The ToolTalk Service - An Inter-Operability Solution** (SunSoft Press/Prentice Hall).
* **ToolTalk Desktop Services Message Set** – Стандартни конвенции за X11/POSIX десктоп среда.
* **ToolTalk Document and Media Exchange Message Set** – Конвенции за обмен на медийни документи и редактори.
