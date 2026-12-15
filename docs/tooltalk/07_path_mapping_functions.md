# 07. Функции за Транслиране на Файлови Пътища

## Проблемът с Файловите Пътища в Мрежови Среди

В гетерогенни Unix среди с NFS (Network File System) и различни точки на монтиране (mount points), един и същ файл може да има различен пълен път на различни машини.

За да поддържа файл-базирани съобщения между различни мрежови хостове, ToolTalk предоставя функции за конвертиране между **локални пътища** (local pathnames) и **канонични мрежови пътища** (canonical netfilenames).

---

## Основни Функции за Конвертиране

1. **`tt_file_netfile(const char *filename)`** – Преобразува локален път на текущия хост в каноничен `netfilename`.
2. **`tt_netfile_file(const char *netfilename)`** – Преобразува каноничен `netfilename` в валиден локален път на текущия хост.
3. **`tt_host_netfile_file(const char *host, const char *netfilename)`** – Преобразува каноничен `netfilename` в локален път, валиден за посочения отдалечен хост (`host`).

---

## Архитектура на транслирането чрез `rpc.ttdbserverd`

```mermaid
sequenceDiagram
    autonumber
    participant App as Приложение (Host A)
    participant TTAPI as ToolTalk API (Host A)
    participant DBServer as rpc.ttdbserverd (Host B)

    App->>TTAPI: tt_host_netfile_file("HostB", netfilename)
    TTAPI->>DBServer: RPC заявка за конвертиране на netfilename
    Note over DBServer: Проверка на NFS mount точки<br/>и файловата база данни
    DBServer-->>TTAPI: Връща валиден локален път за Host B
    TTAPI-->>App: Връща конвертирания string
    Note over App: Паметта се освобождава с tt_free()
```

---

## Таблица с Кодове за Грешка при `tt_host_netfile_file`

| Код за грешка | Описание |
| :--- | :--- |
| **`TT_ERR_PATH`** | Подаденият `netfilename` не е валиден каноничен мрежов път. |
| **`TT_ERR_DBAVAIL`** | Демонът `rpc.ttdbserverd` на отдалечения хост не може да бъде достигнат. |
| **`TT_ERR_DBEXIST`** | Демонът `rpc.ttdbserverd` не е инсталиран правилно на отдалечения хост. |
| **`TT_ERR_UNIMP`** | Версията на `rpc.ttdbserverd` на отдалечения хост не поддържа тази функция. |
| **`TT_ERR_POINTER`** | Подаден е невалиден указател или NULL. |
