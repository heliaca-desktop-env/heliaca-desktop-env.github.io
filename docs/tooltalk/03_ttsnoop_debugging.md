# 03. Използване на TTSnoop за Дебъгване

## Какво е TTSnoop?

**TTSnoop** е графичен инструмент с GUI за CDE, който позволява на софтуерните инженери да:
- Създават и изпращат персонализирани ToolTalk съобщения в реално време.
- Дефинират и регистрират шаблони (patterns) за наблюдение на трафика.
- Проследяват и инспектират съдържанието, аргументите и параметрите на всички преминаващи съобщения през `ttsession`.

---

## Архитектура на работа с TTSnoop

```mermaid
flowchart LR
    subgraph UI ["TTSnoop Графичен Интерфейс"]
        Composer["Message Composer<br/>(Създаване на съобщения)"]
        PatternReg["Pattern Registrar<br/>(Регистрация на шаблони)"]
        DisplayPane["Message Inspector Pane<br/>(Монитор на съобщения)"]
    end

    subgraph Server ["ToolTalk Session Server"]
        TTSession["ttsession daemon"]
    end

    subgraph Apps ["Други CDE Приложения"]
        App1["CDE Editor (напр. CoEd)"]
        App2["File Manager"]
    end

    Composer -->|"Изпраща съобщение"| TTSession
    TTSession -->|"Рутира съобщение"| App1
    App1 -->|"Отговаря / Праща Notice"| TTSession
    TTSession -->|"Доставя по регистриран Pattern"| DisplayPane
    PatternReg -->|"Регистрира филтри"| TTSession
```

---

## Основни функции на TTSnoop

### 1. Композиране и Изпращане на Съобщения (Composing & Sending)
В диалоговия прозорец за създаване на съобщение можете да конфигурирате:
- **Scope:** `Session`, `File`, `Both`.
- **Class:** `Notice`, `Request`.
- **Address:** `Procedure`, `Handler`.
- **Op:** Името на операцията (напр. `Get_Status`, `Quit`, `Display`).
- **Args:** Добавяне на произволен брой аргументи с типове (integer, string, bytes).

### 2. Мониторинг и Инспекция (Displaying Message Components)
TTSnoop показва всички компоненти на пристигащите съобщения:
- Идентификатор на съобщението (`tt_message_id`).
- Подател (`sender procid`).
- Получател (`handler procid`).
- Състояние (`TT_SENT`, `TT_HANDLED`, `TT_FAILED`, `TT_REJECTED`).
- Всички Context slots и ENV_ променливи.
