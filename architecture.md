# **ДЕТАЛЬНАЯ АРХИТЕКТУРА ЗАЩИЩЁННОГО ШЛЮЗА ПРИЁМА МЕДИЦИНСКИХ ИССЛЕДОВАНИЙ**

## **СЛОВАРЬ ТЕРМИНОВ И АББРЕВИАТУР**

| Термин | Расшифровка |
|--------|-------------|
| РМИС | Региональная Медицинская Информационная Система |
| ЭМК | Электронная Медицинская Карта |
| МИС | Медицинская Информационная Система |
| АРМ | Автоматизированное Рабочее Место |
| API | Application Programming Interface (Интерфейс Программирования Приложений) |
| HTTPS | Hypertext Transfer Protocol Secure (Безопасный Протокол Передачи Гипертекста) |
| TLS | Transport Layer Security (Безопасность Транспортного Уровня) |
| HMAC | Hash-based Message Authentication Code (Код Аутентификации Сообщений на Основе Хеша) |
| SHA | Secure Hash Algorithm (Алгоритм Безопасного Хеширования) |
| UUID | Universally Unique Identifier (Универсальный Уникальный Идентификатор) |
| JSON | JavaScript Object Notation (Формат Представления Данных) |
| UTF-8 | 8-bit Unicode Transformation Format (Кодировка Юникод) |
| СУБД | Система Управления Базами Данных |
| SQL | Structured Query Language (Структурированный Язык Запросов) |
| VLAN | Virtual Local Area Network (Виртуальная Локальная Сеть) |
| МЭ | Межсетевой Экран |
| NGFW | Next Generation Firewall (Межсетевой Экран Нового Поколения) |
| ВМ | Виртуальная Машина |
| ЦОД | Центр Обработки Данных |
| SIEM | Security Information and Event Management (Управление Информацией и Событиями Безопасности) |
| DDoS | Distributed Denial of Service (Распределённая Атака типа «Отказ в Обслуживании») |
| Репликация | Процесс копирования данных между серверами для обеспечения доступности |
| Идемпотентность | Свойство операции давать одинаковый результат при повторном выполнении |

---

## **1. ОБЩАЯ КОМПОНЕНТНАЯ АРХИТЕКТУРА СИСТЕМЫ**

```mermaid
flowchart TB
    subgraph HOSPITALS["БОЛЬНИЦЫ 20+ УЧРЕЖДЕНИЙ"]
        H1["Больница 1<br/>МИС + Интеграционный узел"]
        H2["Больница 2<br/>МИС + Интеграционный узел"]
        HN["Больница N<br/>МИС + Интеграционный узел"]
    end
    
    subgraph INTERNET["КАНАЛЫ СВЯЗИ"]
        TLS1["TLS 1.3<br/>HTTPS канал"]
        TLS2["TLS 1.3<br/>HTTPS канал"]
        TLSN["TLS 1.3<br/>HTTPS канал"]
    end
    
    subgraph PERIMETER["ПЕРИМЕТР ЗАЩИТЫ"]
        NGFW["МЭ нового поколения<br/>NGFW: DPI, IPS, AV<br/>Ограничение частоты<br/>SSL Inspection"]
        LB["Балансировщик нагрузки<br/>Распределение запросов<br/>Health checks"]
    end
    
    subgraph DMZ["DMZ ЗОНА"]
        APIGW["API Gateway<br/>Входная точка API<br/>Лимиты: размер, частота,<br/>время, соединения"]
    end
    
    subgraph APPSERVER["СЕРВЕРЫ ПРИЛОЖЕНИЙ"]
        subgraph VALIDATOR["МОДУЛЬ 1: VALIDATOR"]
            V1["Проверка схемы JSON<br/>Обязательные поля<br/>Типы данных<br/>Временное окно"]
        end
        
        subgraph AUTHENTICATOR["МОДУЛЬ 2: AUTHENTICATOR"]
            A1["Аутентификация больницы<br/>Проверка HMAC-SHA-256<br/>Безопасное сравнение<br/>Ключ на больницу"]
        end
        
        subgraph IDEMPOTENCY["МОДУЛЬ 3: IDEMPOTENCY SERVICE"]
            I1["Проверка message_id<br/>Поиск дублей<br/>Атомарная резервация<br/>Хеш содержимого"]
        end
        
        subgraph CONTEXT["МОДУЛЬ 4: CONTEXT AUTHORIZER"]
            C1["Сверка с базой направлений<br/>owner_hospital_id<br/>patient_id<br/>referral_id"]
        end
        
        subgraph DECISION["МОДУЛЬ 5: DECISION SERVICE"]
            D1["Принятие решения<br/>ACCEPTED / REJECTED /<br/>REVIEW_REQUIRED<br/>Атомарная фиксация"]
        end
    end
    
    subgraph DATABASES["СИСТЕМЫ ХРАНЕНИЯ ДАННЫХ"]
        subgraph REFERRALDB["БАЗА НАПРАВЛЕНИЙ"]
            RD1["Таблица: referrals<br/>Таблица: hospitals<br/>Таблица: patients<br/>Только чтение для шлюза"]
        end
        
        subgraph MESSAGEDB["БАЗА СООБЩЕНИЙ"]
            MD1["Таблица: messages<br/>Таблица: decisions<br/>Таблица: audit_log<br/>Хеши и статусы"]
        end
        
        subgraph ARCHIVE["АРХИВ РМИС"]
            AR1["Принятые результаты<br/>Статус ACCEPTED<br/>Интеграция с ЭМК<br/>DICOM хранилище"]
        end
        
        subgraph QUEUE["ОЧЕРЕДЬ ПРОВЕРКИ"]
            Q1["Статус REVIEW_REQUIRED<br/>Ручная проверка оператором<br/>Интерфейс для врача"]
        end
    end
    
    subgraph SECURITY["СИСТЕМЫ БЕЗОПАСНОСТИ"]
        HSM["HSM модуль<br/>Хранение ключей HMAC<br/>Генерация ключей<br/>Защита от извлечения"]
        AUDIT["Audit Service<br/>Журнал всех событий<br/>Структурированные логи<br/>Неизменяемость"]
        DASHBOARD["Панель безопасности<br/>Мониторинг отказов<br/>Очередь проверки<br/>Алерты и отчёты"]
    end
    
    subgraph ADMIN["АДМИНИСТРИРОВАНИЕ"]
        ADM1["Ролевой доступ<br/>Администратор ИБ<br/>Проверяющий оператор<br/>Аудитор"]
    end
    
    H1 --> TLS1 --> NGFW
    H2 --> TLS2 --> NGFW
    HN --> TLSN --> NGFW
    
    NGFW --> LB
    LB --> APIGW
    
    APIGW --> VALIDATOR
    VALIDATOR --> AUTHENTICATOR
    AUTHENTICATOR --> IDEMPOTENCY
    IDEMPOTENCY --> CONTEXT
    CONTEXT --> DECISION
    
    DECISION --> ARCHIVE
    DECISION --> QUEUE
    DECISION --> MESSAGEDB
    
    CONTEXT --> REFERRALDB
    IDEMPOTENCY --> MESSAGEDB
    AUTHENTICATOR --> HSM
    
    VALIDATOR --> AUDIT
    AUTHENTICATOR --> AUDIT
    IDEMPOTENCY --> AUDIT
    CONTEXT --> AUDIT
    DECISION --> AUDIT
    
    AUDIT --> DASHBOARD
    MESSAGEDB --> DASHBOARD
    QUEUE --> DASHBOARD
    
    ADM1 --> DASHBOARD
    
    style HOSPITALS fill:#f0f0f0,stroke:#666,stroke-width:2px
    style INTERNET fill:#e6f3ff,stroke:#0066cc,stroke-width:2px
    style PERIMETER fill:#ffe6e6,stroke:#cc0000,stroke-width:2px
    style DMZ fill:#fff2e6,stroke:#ff9933,stroke-width:2px
    style APPSERVER fill:#e6ffe6,stroke:#009900,stroke-width:2px
    style DATABASES fill:#f0e6ff,stroke:#9933cc,stroke-width:2px
    style SECURITY fill:#ffffcc,stroke:#cccc00,stroke-width:2px
    style ADMIN fill:#e6f7ff,stroke:#0099cc,stroke-width:2px
```

**Рисунок 1 — Общая компонентная архитектура защищённого шлюза**

---

## **2. ДЕТАЛЬНОЕ ОПИСАНИЕ КОМПОНЕНТОВ**

### **2.1. Больницы (Интеграционные узлы)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Формирование и отправка результатов медицинских исследований в региональный шлюз |
| **Функции** | 1. Регистрация пациентов и создание направлений в локальной МИС<br>2. Формирование сообщения с результатами исследования<br>3. Каноническая сериализация полей (фиксированный порядок, UTF-8)<br>4. Вычисление HMAC-SHA-256 с секретным ключом больницы<br>5. Отправка запроса через HTTPS (TLS 1.3) |
| **Состав сообщения** | hospital_id (UUID), message_id (UUID), referral_id (UUID), patient_id (UUID), study_type (строка), result (текст/JSON), created_at (ISO 8601), mac (HMAC) |
| **Контроль безопасности** | Только вымышленные данные в учебном стенде; реальные ключи хранятся в защищённом хранилище; ключ отдельный для каждой больницы |
| **Взаимодействие** | Отправляет запросы → API Gateway; Получает ответы: ACCEPTED, REJECTED, REVIEW_REQUIRED |

---

### **2.2. API Gateway (Шлюз прикладного уровня)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Входная точка для всех внешних запросов, первичный контроль и маршрутизация |
| **Функции** | 1. Приём HTTPS-запросов от больниц<br>2. Ограничение размера тела запроса (защита от oversized-атак)<br>3. Ограничение частоты запросов (rate limiting) на больницу и IP<br>4. Ограничение числа одновременных соединений<br>5. Контроль времени обработки (timeout)<br>6. Маршрутизация валидных запросов в Validator |
| **Лимиты** | Размер тела: ≤ N байт (например, 10 МБ); Частота: ≤ X запросов/минуту на больницу; Соединения: ≤ Y одновременных; Время: ≤ Z секунд на обработку |
| **Контроль безопасности** | Лимиты предотвращают исчерпание ресурсов (сценарий A6); ответы об ошибках не раскрывают внутреннюю структуру; логирование превышений лимитов |
| **Взаимодействие** | Принимает от → Больницы; Передаёт в → Validator; Возвращает ошибки → 429 Too Many Requests, 413 Payload Too Large, 408 Timeout |

---

### **2.3. Validator (Модуль проверки структуры)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Проверка синтаксической корректности сообщения перед криптографическими проверками |
| **Функции** | 1. Проверка формата JSON (синтаксический анализ)<br>2. Проверка наличия обязательных полей (hospital_id, message_id, referral_id, patient_id, study_type, result, created_at, mac)<br>3. Запрет неизвестных/лишних полей (защита от инъекций метаданных)<br>4. Проверка типов данных (UUID, строки, даты)<br>5. Проверка допустимого временного окна (created_at не в будущем, не старше N дней)<br>6. Каноническая сериализация для последующего HMAC |
| **Контроль безопасности** | Запрет неизвестных полей предотвращает инъекции; каноническая сериализация обеспечивает однозначное вычисление HMAC; раннее отклонение некорректных запросов снижает нагрузку |
| **Взаимодействие** | Принимает от → API Gateway; Передаёт в → Authenticator; Возвращает ошибки → INVALID_FORMAT, INVALID_VALUE, TIMEOUT |
| **Алгоритм** | Если JSON некорректен → INVALID_FORMAT; Если нет обязательных полей → INVALID_FORMAT; Если есть лишние поля → INVALID_FORMAT; Если типы не совпадают → INVALID_VALUE; Если время вне окна → INVALID_VALUE; Иначе → PASS |

---

### **2.4. Authenticator (Модуль аутентификации)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Проверка подлинности отправителя и целостности сообщения через HMAC |
| **Функции** | 1. Извлечение hospital_id из запроса<br>2. Поиск секретного ключа K для данной больницы (из HSM или защищённого хранилища)<br>3. Каноническая сериализация тех же полей, что отправитель<br>4. Вычисление ожидаемого HMAC-SHA-256(K, сообщение)<br>5. Безопасное сравнение переданного mac и вычисленного HMAC (constant-time comparison)<br>6. Логирование неудачных попыток аутентификации |
| **Контроль безопасности** | Отдельный ключ для каждой больницы; безопасное сравнение предотвращает timing-атаки; ключи не передаются в запросе и не показываются в интерфейсе; серия неудач формирует событие безопасности |
| **Взаимодействие** | Принимает от → Validator; Запрашивает ключи → HSM; Передаёт в → Idempotency Service; Возвращает ошибки → INVALID_MAC |
| **Алгоритм** | Найти ключ K по hospital_id; Вычислить HMAC_expected = HMAC-SHA-256(K, каноническое_сообщение); Если HMAC_received == HMAC_expected (constant-time) → PASS; Иначе → INVALID_MAC + событие в Audit |

---

### **2.5. Idempotency Service (Сервис идемпотентности)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Обнаружение повторных сообщений и предотвращение дублирования записей |
| **Функции** | 1. Поиск пары (hospital_id + message_id) в базе сообщений<br>2. Если не найден → атомарная резервация идентификатора (транзакция с уникальным ограничением)<br>3. Если найден → сравнение хеша содержимого нового сообщения с stored_hash<br>4. Если хеши совпадают → возврат сохранённого ответа без второй записи (идемпотентный повтор)<br>5. Если хеши различаются → отклонение как конфликт (ID_CONFLICT) |
| **Контроль безопасности** | Уникальный индекс в базе на (hospital_id, message_id); транзакционная запись предотвращает гонки; хеш содержимого обнаруживает подмену при повторе |
| **Взаимодействие** | Принимает от → Authenticator; Запрашивает/записывает в → MessageDB; Передаёт в → Context Authorizer; Возвращает → ACCEPTED_CACHED (повтор) или ID_CONFLICT (подмена) |
| **Алгоритм** | SELECT stored_hash FROM messages WHERE hospital_id = ? AND message_id = ?; Если не найден → INSERT с резервацией → CONTINUE; Если найден и hash(new) == stored_hash → вернуть сохранённый ответ; Если найден и hash(new) != stored_hash → ID_CONFLICT + аудит |

---

### **2.6. Context Authorizer (Модуль контекстной авторизации)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Проверка прав больницы на отправку результата по конкретному направлению и пациенту |
| **Функции** | 1. Поиск направления по referral_id в доверенной базе направлений<br>2. Проверка существования направления (UNKNOWN_REFERRAL если нет)<br>3. Сверка owner_hospital_id направления с аутентифицированным hospital_id (WRONG_OWNER если не совпадает)<br>4. Сверка patient_id направления с patient_id сообщения (CONTEXT_MISMATCH если не совпадает)<br>5. При CONTEXT_MISMATCH → пометка на ручную проверку (REVIEW_REQUIRED) |
| **Контроль безопасности** | Серверная проверка в доверенной базе; направление не передаётся клиенту; несовпадение пациента не записывается в ЭМК автоматически |
| **Взаимодействие** | Принимает от → Idempotency Service; Запрашивает → ReferralDB; Передаёт в → Decision Service; Возвращает ошибки → UNKNOWN_REFERRAL, WRONG_OWNER, CONTEXT_MISMATCH |
| **Алгоритм** | SELECT owner_hospital_id, patient_id FROM referrals WHERE referral_id = ?; Если не найден → UNKNOWN_REFERRAL; Если owner_hospital_id != hospital_id → WRONG_OWNER; Если patient_id != message.patient_id → CONTEXT_MISMATCH; Иначе → CONTEXT_OK |

---

### **2.7. Decision Service (Сервис принятия решений)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Принятие итогового решения о судьбе сообщения на основе результатов всех проверок |
| **Функции** | 1. Сбор результатов от Validator, Authenticator, Idempotency, Context Authorizer<br>2. Применение таблицы решений:<br>&nbsp;&nbsp;- Любая ошибка/запрет → REJECTED<br>&nbsp;&nbsp;- Несовпадение пациента → REVIEW_REQUIRED<br>&nbsp;&nbsp;- Все проверки пройдены → ACCEPTED<br>3. Атомарная фиксация: статус сообщения + запись в целевое хранилище + событие аудита<br>4. Формирование ответа клиенту: decision_id + код причины |
| **Таблица решений** | INVALID_FORMAT → REJECTED; INVALID_MAC → REJECTED; ID_CONFLICT → REJECTED; UNKNOWN_REFERRAL → REJECTED; WRONG_OWNER → REJECTED; CONTEXT_MISMATCH → REVIEW_REQUIRED; ALL_PASS → ACCEPTED |
| **Контроль безопасности** | Явные правила без обхода стадий; атомарность предотвращает частичную запись; ответ не раскрывает внутренние детали |
| **Взаимодействие** | Принимает от → Context Authorizer; Записывает в → Archive (ACCEPTED) или Queue (REVIEW_REQUIRED); Записывает в → MessageDB + Audit Service; Возвращает → decision_id + status |

---

### **2.8. Audit Service (Сервис аудита)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Структурированное журналирование всех событий безопасности и решений |
| **Функции** | 1. Запись каждого решения шлюза (ACCEPTED, REJECTED, REVIEW_REQUIRED)<br>2. Фиксация: timestamp, hospital_id, message_id, decision_id, статус, код причины, IP-адрес<br>3. Структурированный формат (JSON) для последующего анализа<br>4. Ограничение доступа к журналу (ролевая модель)<br>5. Интеграция с внешней SIEM (для промышленной эксплуатации) |
| **Контроль безопасности** | Неизменяемость записей (WORM-хранилище в продакшене); раздельный доступ для аудиторов; агрегированные события для лимитов (чтобы журналирование не вызвало отказ) |
| **Взаимодействие** | Принимает от → Все модули (Validator, Authenticator, Idempotency, Context, Decision); Передаёт в → Dashboard; Экспорт → SIEM |
| **Структура события** | {event_id, timestamp, module, hospital_id, message_id, decision, reason_code, ip_address, user_agent} |

---

### **2.9. Панель безопасности (Security Dashboard)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Визуализация событий безопасности, мониторинг отказов и очередь ручной проверки |
| **Функции** | 1. Отображение отказов (REJECTED) с фильтрацией по больнице, времени, причине<br>2. Очередь ручной проверки (REVIEW_REQUIRED) с интерфейсом для оператора<br>3. Статистика: число запросов, процент отказов, топ причин<br>4. Алерты при аномальной активности (серия отказов, превышение лимитов)<br>5. Ролевой доступ: администратор ИБ, проверяющий оператор, аудитор |
| **Контроль безопасности** | Отдельная учётная запись для доступа; роли разграничивают права (администратор видит всё, оператор — только очередь); аудит действий в панели |
| **Взаимодействие** | Читает из → Audit Service, MessageDB, Queue; Доступ → Администраторы ИБ, Операторы проверки |

---

### **2.10. HSM (Hardware Security Module)**

| Параметр | Описание |
|----------|----------|
| **Назначение** | Защищённое хранение и использование секретных ключей HMAC |
| **Функции** | 1. Генерация ключей для больниц (аппаратный ГСЧ)<br>2. Хранение ключей в защищённой памяти (неизвлекаемые)<br>3. Вычисление HMAC внутри модуля (ключ не покидает HSM)<br>4. Ротация и отзыв ключей<br>5. Аудит доступа к ключам |
| **Контроль безопасности** | Ключи не передаются в приложение; защита от извлечения даже при компрометации сервера; физическая защита модуля; сертифицированные средства (для продакшена — ФСБ/ФСТЭК) |
| **Взаимодействие** | Запросы от → Authenticator; Управление → Администратор ИБ |

---

## **3. АРХИТЕКТУРА БАЗ ДАННЫХ (СУБД)**

### **3.1. Схема базы данных направлений (ReferralDB)**

```mermaid
erDiagram
    HOSPITALS ||--o{ REFERRALS : "владеет"
    PATIENTS ||--o{ REFERRALS : "имеет"
    
    HOSPITALS {
        UUID hospital_id PK
        VARCHAR hospital_name
        VARCHAR inn
        VARCHAR ogrn
        BOOLEAN is_active
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    
    PATIENTS {
        UUID patient_id PK
        VARCHAR last_name
        VARCHAR first_name
        VARCHAR middle_name
        DATE birth_date
        VARCHAR snils
        VARCHAR policy_oms
        TIMESTAMP created_at
    }
    
    REFERRALS {
        UUID referral_id PK
        UUID hospital_id FK
        UUID patient_id FK
        VARCHAR study_type
        VARCHAR diagnosis_code
        TEXT clinical_notes
        TIMESTAMP created_at
        TIMESTAMP expiration_date
        VARCHAR status
    }
```

**Рисунок 2 — Схема базы данных направлений**

**Таблица hospitals:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| hospital_id | UUID | Уникальный идентификатор больницы | PRIMARY KEY, NOT NULL |
| hospital_name | VARCHAR(255) | Полное наименование больницы | NOT NULL |
| inn | VARCHAR(12) | ИНН организации | UNIQUE, NOT NULL |
| ogrn | VARCHAR(13) | ОГРН организации | UNIQUE, NOT NULL |
| is_active | BOOLEAN | Флаг активности | DEFAULT TRUE |
| created_at | TIMESTAMP | Дата создания записи | DEFAULT NOW() |
| updated_at | TIMESTAMP | Дата последнего обновления | ON UPDATE NOW() |

**Таблица patients:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| patient_id | UUID | Уникальный идентификатор пациента | PRIMARY KEY, NOT NULL |
| last_name | VARCHAR(100) | Фамилия | NOT NULL |
| first_name | VARCHAR(100) | Имя | NOT NULL |
| middle_name | VARCHAR(100) | Отчество | NULL |
| birth_date | DATE | Дата рождения | NOT NULL |
| snils | VARCHAR(11) | СНИЛС | UNIQUE, NOT NULL |
| policy_oms | VARCHAR(20) | Полис ОМС | UNIQUE, NOT NULL |
| created_at | TIMESTAMP | Дата создания записи | DEFAULT NOW() |

**Таблица referrals:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| referral_id | UUID | Уникальный идентификатор направления | PRIMARY KEY, NOT NULL |
| hospital_id | UUID | Владелец направления (больница) | FOREIGN KEY → hospitals.hospital_id, NOT NULL |
| patient_id | UUID | Пациент, кому выдано направление | FOREIGN KEY → patients.patient_id, NOT NULL |
| study_type | VARCHAR(50) | Тип исследования (КТ, МРТ, рентген) | NOT NULL |
| diagnosis_code | VARCHAR(10) | Код диагноза по МКБ-10 | NULL |
| clinical_notes | TEXT | Клинические заметки | NULL |
| created_at | TIMESTAMP | Дата выдачи направления | DEFAULT NOW(), NOT NULL |
| expiration_date | TIMESTAMP | Срок действия направления | NOT NULL |
| status | VARCHAR(20) | Статус (ACTIVE, USED, EXPIRED, CANCELLED) | DEFAULT 'ACTIVE' |

**Индексы:**
- `idx_referrals_hospital_patient` ON referrals(hospital_id, patient_id) — для быстрой сверки
- `idx_referrals_expiration` ON referrals(expiration_date) — для очистки устаревших
- `idx_patients_snils` ON patients(snils) — для поиска по СНИЛС

**Права доступа:**
- Шлюз: SELECT (только чтение)
- Администратор: INSERT, UPDATE, DELETE
- Аудитор: SELECT

---

### **3.2. Схема базы данных сообщений (MessageDB)**

```mermaid
erDiagram
    MESSAGES ||--o{ DECISIONS : "имеет"
    MESSAGES ||--o{ AUDIT_LOG : "генерирует"
    
    MESSAGES {
        UUID message_id PK
        UUID hospital_id FK
        VARCHAR content_hash
        JSONB content_snapshot
        TIMESTAMP received_at
        VARCHAR status
    }
    
    DECISIONS {
        UUID decision_id PK
        UUID message_id FK
        VARCHAR decision_type
        VARCHAR reason_code
        TEXT reason_detail
        TIMESTAMP decided_at
    }
    
    AUDIT_LOG {
        UUID event_id PK
        TIMESTAMP timestamp
        VARCHAR module
        UUID message_id FK
        UUID hospital_id FK
        VARCHAR event_type
        JSONB event_data
        VARCHAR ip_address
    }
```

**Рисунок 3 — Схема базы данных сообщений**

**Таблица messages:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| message_id | UUID | Уникальный идентификатор сообщения | PRIMARY KEY, NOT NULL |
| hospital_id | UUID | Идентификатор больницы-отправителя | FOREIGN KEY, NOT NULL |
| content_hash | VARCHAR(64) | SHA-256 хеш канонического содержимого | NOT NULL, INDEX |
| content_snapshot | JSONB | Снимок содержимого для аудита | NULL |
| received_at | TIMESTAMP | Время получения шлюзом | DEFAULT NOW(), NOT NULL |
| status | VARCHAR(20) | Статус обработки (PENDING, ACCEPTED, REJECTED, REVIEW) | DEFAULT 'PENDING' |

**Уникальные ограничения:**
- `uniq_hospital_message` UNIQUE(hospital_id, message_id) — предотвращает дубли

**Таблица decisions:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| decision_id | UUID | Уникальный идентификатор решения | PRIMARY KEY, NOT NULL |
| message_id | UUID | Ссылка на сообщение | FOREIGN KEY → messages.message_id, UNIQUE, NOT NULL |
| decision_type | VARCHAR(20) | Тип решения (ACCEPTED, REJECTED, REVIEW_REQUIRED) | NOT NULL |
| reason_code | VARCHAR(50) | Код причины (INVALID_MAC, WRONG_OWNER, etc.) | NOT NULL |
| reason_detail | TEXT | Детали причины (без медицинских данных) | NULL |
| decided_at | TIMESTAMP | Время принятия решения | DEFAULT NOW(), NOT NULL |

**Таблица audit_log:**
| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| event_id | UUID | Уникальный идентификатор события | PRIMARY KEY, NOT NULL |
| timestamp | TIMESTAMP | Время события | DEFAULT NOW(), NOT NULL, INDEX |
| module | VARCHAR(50) | Модуль-источник (Validator, Authenticator, etc.) | NOT NULL |
| message_id | UUID | Ссылка на сообщение | FOREIGN KEY, INDEX |
| hospital_id | UUID | Идентификатор больницы | FOREIGN KEY, INDEX |
| event_type | VARCHAR(50) | Тип события (REJECTED, ACCEPTED, RATE_LIMIT, etc.) | NOT NULL |
| event_data | JSONB | Детали события (структурированные) | NOT NULL |
| ip_address | INET | IP-адрес отправителя | NULL |

**Индексы для производительности:**
- `idx_audit_timestamp` ON audit_log(timestamp DESC) — для последних событий
- `idx_audit_hospital` ON audit_log(hospital_id, timestamp) — для фильтра по больнице
- `idx_audit_event_type` ON audit_log(event_type) — для статистики
- `idx_messages_status` ON messages(status) — для поиска по статусу

**Партиционирование (для продакшена):**
- `audit_log` партиционируется по месяцам: `PARTITION BY RANGE (timestamp)`
- Ретенция: 90 дней онлайн, далее архивация в холодное хранилище

---

## **4. СЕТЕВАЯ АРХИТЕКТУРА**

```mermaid
flowchart TB
    subgraph EXTERNAL["ВНЕШНИЙ КОНТУР"]
        direction TB
        H1["Больница 1<br/>192.168.10.0/24"]
        H2["Больница 2<br/>192.168.20.0/24"]
        HN["Больница N<br/>192.168.N0.0/24"]
    end
    
    subgraph INTERNET["ИНТЕРНЕТ КАНАЛЫ"]
        direction TB
        TLS["TLS 1.3<br/>Шифрование трафика"]
    end
    
    subgraph PERIMETER["ПЕРИМЕТР ЦОД"]
        direction TB
        NGFW["МЭ периметра<br/>10.0.0.1<br/>Правила:<br/>- Разрешить HTTPS 443<br/>- DPI, IPS, AV<br/>- Rate limiting<br/>- GeoIP фильтрация"]
    end
    
    subgraph DMZ["DMZ ЗОНА<br/>10.0.1.0/24"]
        direction TB
        LB["Балансировщик<br/>10.0.1.10<br/>VIP: 10.0.1.100:443<br/>Health checks<br/>SSL termination"]
        APIGW["API Gateway<br/>10.0.1.20-30<br/>Горизонтальное масштабирование<br/>Лимиты на уровне приложения"]
    end
    
    subgraph APP_TIER["УРОВЕНЬ ПРИЛОЖЕНИЙ<br/>10.0.2.0/24"]
        direction TB
        APP1["App Server 1<br/>10.0.2.10<br/>Validator, Authenticator,<br/>Idempotency, Context,<br/>Decision"]
        APP2["App Server 2<br/>10.0.2.11<br/>Горизонтальное масштабирование<br/>Stateless архитектура"]
        APPN["App Server N<br/>10.0.2.12<br/>Авто-скейлинг по CPU/RAM"]
    end
    
    subgraph DATA_TIER["УРОВЕНЬ ДАННЫХ<br/>10.0.3.0/24"]
        direction TB
        DB1["PostgreSQL Primary<br/>10.0.3.10<br/>ReferralDB, MessageDB<br/>Синхронная репликация"]
        DB2["PostgreSQL Replica<br/>10.0.3.11<br/>Чтение для аудита<br/>Асинхронная репликация"]
        REDIS["Redis Cluster<br/>10.0.3.20-22<br/>Кеширование направлений<br/>Rate limiting counters"]
        HSM["HSM Модуль<br/>10.0.3.30<br/>Ключи HMAC<br/>Отдельный VLAN"]
    end
    
    subgraph STORAGE["ХРАНИЛИЩА"]
        direction TB
        ARCHIVE["Архив РМИС<br/>10.0.4.10<br/>S3-совместимое<br/>Принятые результаты"]
        QUEUE["Очередь проверки<br/>10.0.4.20<br/>RabbitMQ / Kafka<br/>REVIEW_REQUIRED"]
        AUDIT["Audit Storage<br/>10.0.4.30<br/>WORM-хранилище<br/>Неизменяемые логи"]
    end
    
    subgraph MANAGEMENT["УПРАВЛЕНИЕ<br/>10.0.100.0/24"]
        direction TB
        DASHBOARD["Панель безопасности<br/>10.0.100.10<br/>Веб-интерфейс"]
        MONITOR["Мониторинг<br/>10.0.100.20<br/>Prometheus, Grafana"]
        SIEM["SIEM система<br/>10.0.100.30<br/>Корреляция событий"]
        BASTION["Bastion Host<br/>10.0.100.40<br/>Единая точка входа<br/>MFA обязательна"]
    end
    
    H1 --> TLS --> NGFW
    H2 --> TLS --> NGFW
    HN --> TLS --> NGFW
    
    NGFW --> LB
    LB --> APIGW
    APIGW --> APP1
    APIGW --> APP2
    APIGW --> APPN
    
    APP1 --> DB1
    APP2 --> DB1
    APPN --> DB1
    
    APP1 --> REDIS
    APP2 --> REDIS
    APPN --> REDIS
    
    APP1 --> HSM
    APP2 --> HSM
    APPN --> HSM
    
    DB1 --> DB2
    APP1 --> ARCHIVE
    APP1 --> QUEUE
    APP1 --> AUDIT
    
    DB2 --> MONITOR
    AUDIT --> SIEM
    AUDIT --> DASHBOARD
    QUEUE --> DASHBOARD
    
    BASTION --> APP1
    BASTION --> DB1
    BASTION --> LB
    
    style EXTERNAL fill:#f0f0f0,stroke:#666
    style PERIMETER fill:#ffe6e6,stroke:#cc0000,stroke-width:2px
    style DMZ fill:#fff2e6,stroke:#ff9933
    style APP_TIER fill:#e6ffe6,stroke:#009900
    style DATA_TIER fill:#f0e6ff,stroke:#9933cc
    style STORAGE fill:#ffffcc,stroke:#cccc00
    style MANAGEMENT fill:#e6f7ff,stroke:#0099cc
```

**Рисунок 4 — Детальная сетевая архитектура**

### **4.1. Сегментация сети**

| Сегмент | Диапазон IP | Назначение | Доступ |
|---------|-------------|------------|--------|
| **Внешний контур** | 192.168.X.0/24 | Сети больниц | Только HTTPS 443 через МЭ |
| **DMZ** | 10.0.1.0/24 | API Gateway, балансировщик | Из интернета: 443; Внутрь: 8080 |
| **Приложения** | 10.0.2.0/24 | Серверы приложений | Из DMZ: 8080; Наружу: запрещено |
| **Данные** | 10.0.3.0/24 | СУБД, Redis, HSM | Из приложений: 5432, 6379; Наружу: запрещено |
| **Хранилища** | 10.0.4.0/24 | Архив, очередь, аудит | Из приложений: 9000, 5672; Наружу: запрещено |
| **Управление** | 10.0.100.0/24 | Мониторинг, панель, SIEM | Только с Bastion; MFA обязательно |

### **4.2. Правила межсетевого экранирования (МЭ)**

| Правило | Источник | Назначение | Порт | Протокол | Действие |
|---------|----------|------------|------|----------|----------|
| 1 | Интернет (больницы) | DMZ (LB) | 443 | TCP | ALLOW |
| 2 | DMZ (APIGW) | Приложения | 8080 | TCP | ALLOW |
| 3 | Приложения | СУБД | 5432 | TCP | ALLOW |
| 4 | Приложения | Redis | 6379 | TCP | ALLOW |
| 5 | Приложения | HSM | 443 | TCP | ALLOW |
| 6 | Приложения | Архив/Очередь/Аудит | 9000/5672 | TCP | ALLOW |
| 7 | Управление | Все сегменты | 22 | TCP | ALLOW (только Bastion) |
| 8 | Все | Интернет | Любой | Любой | DENY |
| 9 | Любой | Любой | Любой | Любой | DENY (по умолчанию) |

### **4.3. Балансировка нагрузки**

**Алгоритм:** Round Robin с health checks
**Health check:** HTTP GET /health каждые 10 секунд
**SSL termination:** На балансировщике (сертификат TLS 1.3)
**Session affinity:** Не требуется (stateless архитектура)
**Автомасштабирование:** По CPU > 70% или RAM > 80%

---

## **5. ПРОЕКТИРОВКА ЦЕНТРОВ ОБРАБОТКИ ДАННЫХ (ЦОД)**

### **5.1. Схема размещения в ЦОД**

```mermaid
flowchart TB
    subgraph DATACENTER1["ЦОД 1 (Основной)<br/>Город А"]
        direction TB
        
        subgraph ZONE1_DMZ["DMZ Зона"]
            LB1["Балансировщик 1<br/>Активный"]
            APIGW1["API Gateway 1-3"]
        end
        
        subgraph ZONE1_APP["Зона приложений"]
            APP1_1["App Server 1"]
            APP1_2["App Server 2"]
            APP1_3["App Server 3"]
        end
        
        subgraph ZONE1_DATA["Зона данных"]
            DB1_PRIMARY["PostgreSQL Primary<br/>Синхронная репликация"]
            REDIS1["Redis Cluster Master"]
            HSM1["HSM Модуль 1"]
        end
        
        subgraph ZONE1_STORAGE["Зона хранения"]
            ARCHIVE1["Архив РМИС (локальный)"]
            AUDIT1["Audit Storage (локальный)"]
        end
    end
    
    subgraph DATACENTER2["ЦОД 2 (Резервный)<br/>Город Б (300+ км)"]
        direction TB
        
        subgraph ZONE2_DMZ["DMZ Зона"]
            LB2["Балансировщик 2<br/>Пассивный"]
            APIGW2["API Gateway 1-3"]
        end
        
        subgraph ZONE2_APP["Зона приложений"]
            APP2_1["App Server 1"]
            APP2_2["App Server 2"]
            APP2_3["App Server 3"]
        end
        
        subgraph ZONE2_DATA["Зона данных"]
            DB2_REPLICA["PostgreSQL Replica<br/>Асинхронная репликация"]
            REDIS2["Redis Cluster Replica"]
            HSM2["HSM Модуль 2"]
        end
        
        subgraph ZONE2_STORAGE["Зона хранения"]
            ARCHIVE2["Архив РМИС (реплика)"]
            AUDIT2["Audit Storage (реплика)"]
        end
    end
    
    subgraph CONNECT["КАНАЛ МЕЖДУ ЦОД"]
        DWDM["DWDM канал<br/>10 Гбит/с<br/>Задержка < 5 мс"]
    end
    
    DATACENTER1 <--> DWDM <--> DATACENTER2
    
    style DATACENTER1 fill:#e6f3ff,stroke:#0066cc,stroke-width:3px
    style DATACENTER2 fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style CONNECT fill:#ffffcc,stroke:#cccc00,stroke-width:2px
```

**Рисунок 5 — Схема размещения в двух ЦОД**

### **5.2. Характеристики ЦОД**

| Параметр | ЦОД 1 (Основной) | ЦОД 2 (Резервный) |
|----------|------------------|-------------------|
| **Расположение** | Город А | Город Б (300+ км от А) |
| **Уровень надёжности** | Tier III | Tier III |
| **Роль** | Активный (Primary) | Пассивный (Hot Standby) |
| **Серверы приложений** | 3 ВМ (8 vCPU, 16 GB RAM) | 3 ВМ (8 vCPU, 16 GB RAM) |
| **СУБД** | Primary (синхронная репликация) | Replica (асинхронная) |
| **Хранилище** | SSD NVMe 2 TB | SSD NVMe 2 TB |
| **Канал связи** | 10 Гбит/с DWDM | 10 Гбит/с DWDM |
| **RPO** | 0 (синхронная репликация) | ≤ 5 минут (асинхронная) |
| **RTO** | < 1 часа (автоматическое переключение) | < 1 часа |

### **5.3. Отказоустойчивость**

**Сценарий 1: Отказ одного сервера приложений**
- Балансировщик исключает узел из ротации (health check failed)
- Запросы перенаправляются на оставшиеся узлы
- Автоматическое восстановление: новая ВМ разворачивается за 2-3 минуты

**Сценарий 2: Отказ Primary СУБД**
- Синхронная репликация обеспечивает актуальность данных на Replica
- Автоматическое переключение (failover) за 30-60 секунд
- Приложение переподключается к новому Primary

**Сценарий 3: Отказ ЦОД 1 (пожар, отключение)**
- DNS переключает трафик на ЦОД 2 (TTL = 60 сек)
- Асинхронная репликация: возможна потеря ≤ 5 минут данных
- RTO: 30-60 минут до полной работоспособности

---

## **6. ПОТОК ДАННЫХ ЧЕРЕЗ СИСТЕМУ**

```mermaid
sequenceDiagram
    participant H as Больница
    participant LB as Балансировщик
    participant APIGW as API Gateway
    participant VAL as Validator
    participant AUTH as Authenticator
    participant IDEM as Idempotency
    participant CONT as Context Authorizer
    participant DEC as Decision Service
    participant DB as MessageDB
    participant REF as ReferralDB
    participant HSM as HSM
    participant ARCH as Архив РМИС
    participant Q as Очередь проверки
    participant AUD as Audit Service
    
    H->>LB: HTTPS POST /api/v1/results
    LB->>APIGW: Распределение запроса
    
    APIGW->>APIGW: Проверка лимитов<br/>(размер, частота, время)
    alt Лимит превышен
        APIGW-->>H: 429 Too Many Requests
        APIGW->>AUD: Событие RATE_LIMIT
    else Лимит в норме
        APIGW->>VAL: Передача сообщения
    end
    
    VAL->>VAL: Проверка JSON схемы
    VAL->>VAL: Проверка обязательных полей
    VAL->>VAL: Проверка типов и времени
    alt Ошибка валидации
        VAL-->>APIGW: INVALID_FORMAT
        APIGW-->>H: 400 Bad Request
        VAL->>AUD: Событие INVALID_FORMAT
    else Валидация успешна
        VAL->>AUTH: Передача в Authenticator
    end
    
    AUTH->>HSM: Запрос ключа по hospital_id
    HSM-->>AUTH: Ключ K (внутри HSM)
    AUTH->>AUTH: Вычисление HMAC-SHA-256
    AUTH->>AUTH: Безопасное сравнение
    alt HMAC не совпадает
        AUTH-->>APIGW: INVALID_MAC
        APIGW-->>H: 401 Unauthorized
        AUTH->>AUD: Событие INVALID_MAC
    else HMAC совпадает
        AUTH->>IDEM: Передача в Idempotency
    end
    
    IDEM->>DB: Поиск (hospital_id + message_id)
    alt message_id не найден
        IDEM->>DB: Атомарная резервация
        IDEM->>CONT: Передача в Context
    else message_id найден
        IDEM->>DB: Сравнение content_hash
        alt Хеш совпадает
            IDEM-->>APIGW: ACCEPTED_CACHED
            APIGW-->>H: 200 OK (кеш)
        else Хеш различается
            IDEM-->>APIGW: ID_CONFLICT
            APIGW-->>H: 409 Conflict
            IDEM->>AUD: Событие ID_CONFLICT
        end
    end
    
    CONT->>REF: Поиск referral_id
    alt Направление не найдено
        CONT-->>APIGW: UNKNOWN_REFERRAL
        APIGW-->>H: 404 Not Found
        CONT->>AUD: Событие UNKNOWN_REFERRAL
    else Направление найдено
        CONT->>CONT: Сверка owner_hospital_id
        alt Владелец не совпадает
            CONT-->>APIGW: WRONG_OWNER
            APIGW-->>H: 403 Forbidden
            CONT->>AUD: Событие WRONG_OWNER
        else Владелец совпадает
            CONT->>CONT: Сверка patient_id
            alt Пациент не совпадает
                CONT-->>DEC: CONTEXT_MISMATCH
            else Пациент совпадает
                CONT-->>DEC: CONTEXT_OK
            end
        end
    end
    
    DEC->>DEC: Применение таблицы решений
    alt REJECTED
        DEC->>DB: Запись статуса REJECTED
        DEC->>AUD: Событие REJECTED
        DEC-->>APIGW: decision_id + reason_code
        APIGW-->>H: 400/401/403/404/409
    else REVIEW_REQUIRED
        DEC->>DB: Запись статуса REVIEW
        DEC->>Q: Помещение в очередь
        DEC->>AUD: Событие REVIEW_REQUIRED
        DEC-->>APIGW: decision_id
        APIGW-->>H: 202 Accepted (на проверке)
    else ACCEPTED
        DEC->>DB: Запись статуса ACCEPTED
        DEC->>ARCH: Запись в архив РМИС
        DEC->>AUD: Событие ACCEPTED
        DEC-->>APIGW: decision_id
        APIGW-->>H: 201 Created
    end
```

**Рисунок 6 — Последовательность обработки запроса**

---

## **7. СЦЕНАРИИ РАЗВЁРТЫВАНИЯ**

### **7.1. Учебный стенд (минимальная конфигурация)**

| Компонент | Конфигурация | Количество |
|-----------|--------------|------------|
| Сервер приложений | 4 vCPU, 8 GB RAM, 100 GB SSD | 1 ВМ |
| СУБД PostgreSQL | 2 vCPU, 4 GB RAM, 50 GB SSD | 1 ВМ (все базы на одном) |
| Redis | 1 vCPU, 2 GB RAM | 1 контейнер |
| Балансировщик | Nginx | 1 контейнер |
| HSM | Программная эмуляция | 1 процесс |
| Панель безопасности | 2 vCPU, 4 GB RAM | 1 ВМ |

**Развёртывание:** Docker Compose на одном хосте
**Время развёртывания:** 30 минут
**Стоимость:** ~5000 руб./мес (облачные ресурсы)

---

### **7.2. Промышленная конфигурация (региональный уровень)**

| Компонент | Конфигурация | Количество |
|-----------|--------------|------------|
| Балансировщик | 4 vCPU, 8 GB RAM | 2 ВМ (active-passive) |
| API Gateway | 8 vCPU, 16 GB RAM | 3-5 ВМ (горизонтальное масштабирование) |
| Серверы приложений | 8 vCPU, 16 GB RAM | 3-6 ВМ (автоскейлинг) |
| PostgreSQL Primary | 16 vCPU, 64 GB RAM, 1 TB NVMe | 2 ВМ (синхронная репликация) |
| PostgreSQL Replica | 16 vCPU, 64 GB RAM, 1 TB NVMe | 2 ВМ (для чтения и аудита) |
| Redis Cluster | 4 vCPU, 16 GB RAM | 3 узла |
| HSM | Аппаратный модуль (сертифицированный) | 2 шт (active-passive) |
| Хранилище архива | S3-совместимое, 10 TB | 1 кластер |
| Очередь (RabbitMQ) | 4 vCPU, 8 GB RAM | 3 узла (кластер) |
| Панель безопасности | 8 vCPU, 16 GB RAM | 2 ВМ |
| SIEM | 16 vCPU, 64 GB RAM, 5 TB | 1 кластер |

**Развёртывание:** Kubernetes + Terraform
**Время развёртывания:** 2-3 недели
**Стоимость:** ~500 000 руб./мес (инфраструктура + лицензии)

---

## **8. МОНИТОРИНГ И АЛЕРТИНГ**

### **8.1. Метрики для сбора**

| Метрика | Тип | Порог алерта | Критичность |
|---------|-----|--------------|-------------|
| Request rate (запросов/сек) | Counter | > 1000 | Средняя |
| Error rate (%) | Gauge | > 5% | Высокая |
| P95 latency (мс) | Histogram | > 500 мс | Средняя |
| HMAC failures (в минуту) | Counter | > 10 | Высокая |
| Rate limit hits (в минуту) | Counter | > 50 | Средняя |
| DB connection pool usage (%) | Gauge | > 80% | Высокая |
| Replication lag (сек) | Gauge | > 30 сек | Критическая |
| Queue depth (сообщений) | Gauge | > 1000 | Средняя |
| Disk usage (%) | Gauge | > 85% | Высокая |
| CPU usage (%) | Gauge | > 80% | Средняя |
| Memory usage (%) | Gauge | > 90% | Высокая |

### **8.2. Дашборды**

**Операционный дашборд:**
- Запросов в секунду (график за 1 час, 24 часа, 7 дней)
- Распределение статусов (ACCEPTED / REJECTED / REVIEW_REQUIRED)
- Топ-5 причин отказов
- P50/P95/P99 latency
- Активные больницы (топ-10 по запросам)

**Дашборд безопасности:**
- HMAC failures по времени
- Rate limit events
- CONTEXT_MISMATCH события
- Попытки доступа с неизвестных IP
- Аномальная активность (серия отказов от одной больницы)

**Дашборд инфраструктуры:**
- Использование ресурсов (CPU, RAM, Disk)
- Репликация СУБД (lag, статус)
- Состояние кластера Redis
- Health checks всех узлов

---

## **9. ПЛАН АВАРИЙНОГО ВОССТАНОВЛЕНИЯ**

### **9.1. Сценарии и действия**

| Сценарий | RPO | RTO | Действия |
|----------|-----|-----|----------|
| Отказ одного сервера приложений | 0 | 5 минут | 1. Балансировщик исключает узел<br>2. Автоскейлинг создаёт новую ВМ<br>3. Развёртывание из образа (2-3 мин) |
| Отказ Primary СУБД | 0 | 1 минута | 1. Автоматический failover на Replica<br>2. Приложение переподключается<br>3. Инцидент логируется |
| Отказ ЦОД 1 | ≤ 5 мин | 30-60 минут | 1. DNS переключает на ЦОД 2<br>2. Активация резервных мощностей<br>3. Проверка целостности данных<br>4. Уведомление НКЦКИ (если КИИ) |
| Компрометация ключа HSM | 0 | 2 часа | 1. Отзыв ключа в HSM<br>2. Генерация нового ключа<br>3. Безопасная доставка в больницу<br>4. Аудит всех операций с ключом |
| Массовая атака (DDoS) | 0 | 15 минут | 1. Включение DDoS-протекции на МЭ<br>2. Rate limiting на уровне ISP<br>3. Гео-блокировка источников атаки<br>4. Уведомление НКЦКИ |

---

## **10. ТРЕБОВАНИЯ К БЕЗОПАСНОСТИ**

### **10.1. Криптографическая защита**

| Компонент | Алгоритм | Длина ключа | Назначение |
|-----------|----------|-------------|------------|
| TLS канал | TLS 1.3 (AES-256-GCM) | 256 бит | Шифрование трафика |
| HMAC | HMAC-SHA-256 | 256 бит | Целостность сообщений |
| Хеш содержимого | SHA-256 | 256 бит | Идемпотентность |
| Пароли (панель) | bcrypt | 12 rounds | Хранение паролей |
| Сессионные токены | JWT (RS256) | 2048 бит | Аутентификация в панели |

### **10.2. Контроль доступа**

**Ролевая модель панели безопасности:**
- **Администратор ИБ**: полный доступ, управление ключами, просмотр всех логов
- **Проверяющий оператор**: только очередь REVIEW_REQUIRED, принятие решений
- **Аудитор**: только чтение логов, без права изменения

**Требования к паролям:**
- Минимум 12 символов
- Заглавные, строчные, цифры, спецсимволы
- Срок действия: 90 дней
- История: последние 10 паролей нельзя повторять
- MFA обязательно для всех ролей

---
