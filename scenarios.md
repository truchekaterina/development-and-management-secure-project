## **ПРЕЗЕНТАЦИЯ: СЦЕНАРИИ ЗАЩИТЫ ОТ УГРОЗ**

### **СЛОВАРЬ ТЕРМИНОВ И АББРЕВИАТУР**

| Термин | Расшифровка |
|--------|-------------|
| РМИС | Региональная Медицинская Информационная Система |
| КИИ | Критическая Информационная Инфраструктура |
| ЭМК | Электронная Медицинская Карта |
| PACS | Picture Archiving and Communication System (Система Архивации и Передачи Медицинских Изображений) |
| DICOM | Digital Imaging and Communications in Medicine (Стандарт Медицинских Изображений) |
| ИВЛ | Искусственная Вентиляция Лёгких |
| АРМ | Автоматизированное Рабочее Место |
| МЭ | Межсетевой Экран |
| NGFW | Next Generation Firewall (Межсетевой Экран Нового Поколения) |
| DPI | Deep Packet Inspection (Глубокий Анализ Пакетов) |
| IPS | Intrusion Prevention System (Система Предотвращения Вторжений) |
| AV | Antivirus (Антивирус) |
| SSL | Secure Sockets Layer (Уровень Защищённых Сокетов) |
| TLS | Transport Layer Security (Безопасность Транспортного Уровня) |
| VPN | Virtual Private Network (Виртуальная Частная Сеть) |
| IPsec | Internet Protocol Security (Безопасность Сетевого Протокола) |
| MFA | Multi-Factor Authentication (Многофакторная Аутентификация) |
| PAM | Privileged Access Management (Управление Привилегированным Доступом) |
| EDR | Endpoint Detection and Response (Обнаружение и Реагирование на Конечных Точках) |
| SIEM | Security Information and Event Management (Управление Информацией и Событиями Безопасности) |
| SOC | Security Operations Center (Центр Операций Безопасности) |
| DLP | Data Loss Prevention (Предотвращение Утечек Данных) |
| UEBA | User and Entity Behavior Analytics (Аналитика Поведения Пользователей и Сущностей) |
| УКЭП | Усиленная Квалифицированная Электронная Подпись |
| C2 | Command and Control (Сервер Управления Ботнетом) |
| VLAN | Virtual Local Area Network (Виртуальная Локальная Сеть) |
| NAC | Network Access Control (Контроль Доступа к Сети) |
| WORM | Write Once Read Many (Однократная Запись, Многократное Чтение) |
| ЦОД | Центр Обработки Данных |
| ЗИП | Запасные Части, Инструменты и Принадлежности |
| СКУД | Система Контроля и Управления Доступом |
| НКЦКИ | Национальный Координационный Центр по Компьютерным Инцидентам |
| ФСТЭК | Федеральная Служба по Техническому и Экспортному Контролю |
| ФСБ | Федеральная Служба Безопасности |
| RPO | Recovery Point Objective (Целевая Точка Восстановления) |
| RTO | Recovery Time Objective (Целевое Время Восстановления) |
| DRP | Disaster Recovery Plan (План Восстановления после Аварии) |
| HMAC | Hash-based Message Authentication Code (Код Аутентификации Сообщений на Основе Хеша) |
| SHA | Secure Hash Algorithm (Алгоритм Безопасного Хеширования) |
| API | Application Programming Interface (Интерфейс Программирования Приложений) |
| JSON | JavaScript Object Notation (Формат Представления Данных) |
| UTF-8 | 8-bit Unicode Transformation Format (Кодировка Юникод) |
| UUID | Universally Unique Identifier (Универсальный Уникальный Идентификатор) |
| DDoS | Distributed Denial of Service (Распределённая Атака типа «Отказ в Обслуживании») |
| APT | Advanced Persistent Threat (Продвинутая Постоянная Угроза) |
| 0-day | Уязвимость Нулевого Дня (Неизвестная Производителю) |

---

# **H1. Ransomware-атака с распространением в технологический контур**

## **Описание угрозы**
Злоумышленник получает доступ через фишинг, разворачивает ransomware (программа-вымогатель) в корпоративной сети, затем перемещается в технологический сегмент и шифрует базы данных ЭМК (Электронная Медицинская Карта) и серверы PACS (Система Архивации и Передачи Медицинских Изображений).

**Последствие:** Прекращение медицинской помощи на 3–7 дней, угроза жизни пациентов.

## **Наше решение**
- Сегментация сети с однонаправленными шлюзами (диоды данных)
- EDR (Обнаружение и Реагирование на Конечных Точках) на всех узлах
- PAM (Управление Привилегированным Доступом) для привилегированных пользователей
- Изолированный контур резервного копирования

---

### **Сценарий атаки БЕЗ защиты**

```mermaid
flowchart LR
    subgraph ATTACK["АТАКА БЕЗ ЗАЩИТЫ"]
        direction LR
        
        PHISH["Фишинговое письмо"] --> ARM1["АРМ бухгалтера заражён"]
        
        ARM1 --> RECON["Разведка сети поиск доверия"]
        
        RECON --> CREDS["Кража учётных данных админа"]
        
        CREDS --> MOVE["Горизонтальное перемещение RDP"]
        
        MOVE --> RMIS["Серверы РМИС ЗАШИФРОВАНЫ"]
        MOVE --> PACS["Сервер PACS ЗАШИФРОВАНО"]
        
        RMIS --> CHAOS["КРИЗИС: Нет доступа к ЭМК 3-7 дней простоя"]
        PACS --> CHAOS
    end
    
    style ATTACK fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style PHISH fill:#ffcccc,stroke:#cc0000
    style ARM1 fill:#ff9999,stroke:#cc0000
    style RECON fill:#ff9999,stroke:#cc0000
    style CREDS fill:#ff6666,stroke:#cc0000
    style MOVE fill:#ff6666,stroke:#cc0000
    style RMIS fill:#ff3333,stroke:#990000,stroke-width:2px
    style PACS fill:#ff3333,stroke:#990000,stroke-width:2px
    style CHAOS fill:#990000,stroke:#660000,color:#fff
```

**Что происходит:** Атака беспрепятственно распространяется от АРМ (Автоматизированное Рабочее Место) бухгалтера через всю сеть до критических серверов. Нет сегментации, нет контроля перемещения.

---

### **Сценарий атаки С защитой**

```mermaid
flowchart LR
    subgraph DEFENSE["АТАКА С ЗАЩИТОЙ"]
        direction LR
        
        PHISH["Фишинговое письмо"] --> ARM1["АРМ бухгалтера"]
        
        ARM1 --> EDR1{"EDR обнаружил?"}
        EDR1 -->|ДА| BLOCK1["Процесс заблокирован"]
        EDR1 -->|НЕТ| RECON["Разведка сети"]
        
        RECON --> SEGMENT{"Сегментация пропускает?"}
        SEGMENT -->|НЕТ| BLOCK2["Доступ в тех-сегмент ЗАПРЕЩЁН"]
        SEGMENT -->|ДА| CREDS["Попытка кражи учётных"]
        
        CREDS --> PAM{"PAM MFA + сессия?"}
        PAM -->|НЕТ| BLOCK3["Эскалация заблокирована"]
        PAM -->|ДА| MOVE["Перемещение"]
        
        MOVE --> DIODE{"Однонаправл. шлюз"}
        DIODE -->|НЕТ| BLOCK4["В тех-сегмент НЕ ПРОШЁЛ"]
        
        BLOCK1 --> SAFE["АТАКА ОСТАНОВЛЕНА"]
        BLOCK2 --> SAFE
        BLOCK3 --> SAFE
        BLOCK4 --> SAFE
    end
    
    style DEFENSE fill:#e6ffe6,stroke:#009900,stroke-width:3px
    style PHISH fill:#ffcccc,stroke:#cc0000
    style ARM1 fill:#ffe699,stroke:#cc9900
    style EDR1 fill:#99ccff,stroke:#0066cc
    style BLOCK1 fill:#99ff99,stroke:#009900
    style RECON fill:#ffe699,stroke:#cc9900
    style SEGMENT fill:#99ccff,stroke:#0066cc
    style BLOCK2 fill:#99ff99,stroke:#009900
    style CREDS fill:#ffe699,stroke:#cc9900
    style PAM fill:#99ccff,stroke:#0066cc
    style BLOCK3 fill:#99ff99,stroke:#009900
    style MOVE fill:#ffe699,stroke:#cc9900
    style DIODE fill:#99ccff,stroke:#0066cc
    style BLOCK4 fill:#99ff99,stroke:#009900
    style SAFE fill:#009900,stroke:#006600,color:#fff,stroke-width:2px
```

**Где остановили:** 
1. **EDR (Обнаружение и Реагирование на Конечных Точках)** — заблокировал выполнение вредоноса на АРМ (Автоматизированное Рабочее Место)
2. **Сегментация** — не пустила в технологический сегмент
3. **PAM (Управление Привилегированным Доступом) + MFA (Многофакторная Аутентификация)** — не дали украсть учётные данные админа
4. **Однонаправленный шлюз** — физически невозможно пройти обратно

---

# **H2. Компрометация канала удалённого доступа подрядчика**

## **Описание угрозы**
Злоумышленник получает учётные данные подрядчика, подключается через VPN (Виртуальная Частная Сеть) к технологическому сегменту, внедряет вредоносное ПО в контроллеры диагностического оборудования.

**Последствие:** Остановка диагностики в 5–10 больницах, задержка диагнозов.

## **Наше решение**
- Выделенный сегмент для подрядчиков
- MFA (Многофакторная Аутентификация) для VPN (Виртуальная Частная Сеть)
- Сессионный мониторинг действий
- Доступ только по заявкам с ограничением по времени

---

### **Сценарий атаки БЕЗ защиты**

```mermaid
flowchart LR
    subgraph ATTACK["АТАКА БЕЗ ЗАЩИТЫ"]
        direction LR
        
        STEAL["Кража учётных данных подрядчика"] --> VPN["Подключение через VPN"]
        
        VPN --> FREE["Свободный доступ ко всей сети"]
        
        FREE --> RECON["Разведка: поиск шлюзов оборудования"]
        
        RECON --> INJECT["Внедрение вредоноса в контроллеры"]
        
        INJECT --> MODIFY["Модификация параметров исследований"]
        
        MODIFY --> STOP["КРИЗИС: Оборудование не работает 5-10 больниц"]
    end
    
    style ATTACK fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style STEAL fill:#ff9999,stroke:#cc0000
    style VPN fill:#ff9999,stroke:#cc0000
    style FREE fill:#ff6666,stroke:#cc0000
    style RECON fill:#ff6666,stroke:#cc0000
    style INJECT fill:#ff3333,stroke:#990000
    style MODIFY fill:#ff3333,stroke:#990000
    style STOP fill:#990000,stroke:#660000,color:#fff
```

**Что происходит:** Подрядчик с украденными учётными данными получает неограниченный доступ ко всей сети и может достичь критического оборудования.

---

### **Сценарий атаки С защитой**

```mermaid
flowchart LR
    subgraph DEFENSE["АТАКА С ЗАЩИТОЙ"]
        direction LR
        
        STEAL["Кража учётных данных подрядчика"] --> VPN["Попытка подключения VPN"]
        
        VPN --> MFA{"MFA пройдена?"}
        MFA -->|НЕТ| BLOCK1["Доступ ОТКЛОНЁН"]
        MFA -->|ДА| TICKET{"Заявка активна?"}
        
        TICKET -->|НЕТ| BLOCK2["Нет заявки — доступа нет"]
        TICKET -->|ДА| SEGMENT["Подключение к выделенному сегменту"]
        
        SEGMENT --> LIMIT{"Доступ только к IP оборудования из заявки?"}
        LIMIT -->|НЕТ| BLOCK3["Доступ к другим ресурсам ЗАПРЕЩЁН"]
        LIMIT -->|ДА| ACCESS["Доступ к разрешённому оборудованию"]
        
        ACCESS --> MONITOR{"Сессионный мониторинг аномалии?"}
        MONITOR -->|ДА| BLOCK4["Сессия прервана алерт в SOC"]
        MONITOR -->|НЕТ| WORK["Легальная работа подрядчика"]
        
        BLOCK1 --> SAFE["АТАКА ОСТАНОВЛЕНА"]
        BLOCK2 --> SAFE
        BLOCK3 --> SAFE
        BLOCK4 --> SAFE
        WORK --> SAFE
    end
    
    style DEFENSE fill:#e6ffe6,stroke:#009900,stroke-width:3px
    style STEAL fill:#ffcccc,stroke:#cc0000
    style VPN fill:#ffe699,stroke:#cc9900
    style MFA fill:#99ccff,stroke:#0066cc
    style BLOCK1 fill:#99ff99,stroke:#009900
    style TICKET fill:#99ccff,stroke:#0066cc
    style BLOCK2 fill:#99ff99,stroke:#009900
    style SEGMENT fill:#99ffcc,stroke:#009966
    style LIMIT fill:#99ccff,stroke:#0066cc
    style BLOCK3 fill:#99ff99,stroke:#009900
    style ACCESS fill:#ccffcc,stroke:#009900
    style MONITOR fill:#99ccff,stroke:#0066cc
    style BLOCK4 fill:#99ff99,stroke:#009900
    style WORK fill:#ccffcc,stroke:#009900
    style SAFE fill:#009900,stroke:#006600,color:#fff,stroke-width:2px
```

**Где остановили:**
1. **MFA (Многофакторная Аутентификация)** — даже с паролем не пройти без второго фактора
2. **Заявка на доступ** — нет активной заявки = нет доступа
3. **Выделенный сегмент** — подрядчик видит только своё оборудование
4. **Сессионный мониторинг** — аномальные действия сразу видны в SOC (Центр Операций Безопасности)

---

# **H3. Атака через цепочку поставки обновлений ПО**

## **Описание угрозы**
Производитель медицинского оборудования рассылает обновления с бэкдором. Обновления автоматически устанавливаются на 20+ аппаратов ИВЛ (Искусственная Вентиляция Лёгких) и диагностических комплексов.

**Последствие:** Одновременный отказ критического оборудования, угроза жизни пациентов на ИВЛ (Искусственная Вентиляция Лёгких).

## **Наше решение**
- Верификация обновлений на изолированном стенде
- Контроль целостности через хеши
- Запрет автоматической загрузки из интернета
- Требование УКЭП (Усиленная Квалифицированная Электронная Подпись) от производителя

---

### **Сценарий атаки БЕЗ защиты**

```mermaid
flowchart LR
    subgraph ATTACK["АТАКА БЕЗ ЗАЩИТЫ"]
        direction LR
        
        COMPROMISE["Инфраструктура производителя скомпрометирована"] --> UPDATE["Обновление с бэкдором"]
        
        UPDATE --> AUTO["Автоматическая загрузка из интернета"]
        
        AUTO --> INSTALL["Установка на 20+ аппаратов в регионе"]
        
        INSTALL --> ACTIVATE["Активация по таймеру или команде C2"]
        
        ACTIVATE --> FAIL["Массовый отказ оборудования"]
        ACTIVATE --> LIE["Ложные показатели жизнедеятельности"]
        
        FAIL --> CRISIS["КРИЗИС: Пациенты на ИВЛ без мониторинга"]
        LIE --> CRISIS
    end
    
    style ATTACK fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style COMPROMISE fill:#ff6666,stroke:#cc0000
    style UPDATE fill:#ff6666,stroke:#cc0000
    style AUTO fill:#ff3333,stroke:#990000
    style INSTALL fill:#ff3333,stroke:#990000
    style ACTIVATE fill:#ff0000,stroke:#660000
    style FAIL fill:#cc0000,stroke:#660000
    style LIE fill:#cc0000,stroke:#660000
    style CRISIS fill:#990000,stroke:#660000,color:#fff
```

**Что происходит:** Автоматическое обновление без проверки доставляет вредонос сразу на все устройства в регионе.

---

### **Сценарий атаки С защитой**

```mermaid
flowchart LR
    subgraph DEFENSE["АТАКА С ЗАЩИТОЙ"]
        direction LR
        
        COMPROMISE["Инфраструктура производителя скомпрометирована"] --> UPDATE["Обновление с бэкдором"]
        
        UPDATE --> DOWNLOAD["Загрузка на изолированный стенд"]
        
        DOWNLOAD --> SIGN{"Проверка УКЭП производителя?"}
        SIGN -->|НЕТ| BLOCK1["Обновление ОТКЛОНЕНО"]
        SIGN -->|ДА| HASH{"Контроль целостности по хешу?"}
        
        HASH -->|НЕТ| BLOCK2["Хеш не совпадает — ОТКЛОНЕНО"]
        HASH -->|ДА| TEST["Тестирование на изолированном стенде"]
        
        TEST --> ANOMALY{"Аномальное поведение обнаружено?"}
        ANOMALY -->|ДА| BLOCK3["Обновление заблокировано алерт в ИБ"]
        ANOMALY -->|НЕТ| APPROVE["Одобрено для установки"]
        
        APPROVE --> INSTALL["Установка на оборудование"]
        INSTALL --> MONITOR{"Мониторинг трафика оборудования"}
        
        MONITOR -->|Аномалия| BLOCK4["Оборудование изолировано от сети"]
        MONITOR -->|Норма| WORK["Оборудование работает штатно"]
        
        BLOCK1 --> SAFE["АТАКА ОСТАНОВЛЕНА"]
        BLOCK2 --> SAFE
        BLOCK3 --> SAFE
        BLOCK4 --> SAFE
        WORK --> SAFE
    end
    
    style DEFENSE fill:#e6ffe6,stroke:#009900,stroke-width:3px
    style COMPROMISE fill:#ffcccc,stroke:#cc0000
    style UPDATE fill:#ffcccc,stroke:#cc0000
    style DOWNLOAD fill:#ffe699,stroke:#cc9900
    style SIGN fill:#99ccff,stroke:#0066cc
    style BLOCK1 fill:#99ff99,stroke:#009900
    style HASH fill:#99ccff,stroke:#0066cc
    style BLOCK2 fill:#99ff99,stroke:#009900
    style TEST fill:#ccffcc,stroke:#009900
    style ANOMALY fill:#99ccff,stroke:#0066cc
    style BLOCK3 fill:#99ff99,stroke:#009900
    style APPROVE fill:#99ff99,stroke:#009900
    style INSTALL fill:#ccffcc,stroke:#009900
    style MONITOR fill:#99ccff,stroke:#0066cc
    style BLOCK4 fill:#99ff99,stroke:#009900
    style WORK fill:#99ff99,stroke:#009900
    style SAFE fill:#009900,stroke:#006600,color:#fff,stroke-width:2px
```

**Где остановили:**
1. **УКЭП (Усиленная Квалифицированная Электронная Подпись) проверка** — подпись не верифицирована = отклонено
2. **Контроль хеша** — целостность не совпадает = отклонено
3. **Тестовый стенд** — аномальное поведение обнаружено до установки
4. **Мониторинг трафика** — даже если прошло, аномалии в сети заметны

---

# **H4. Массовая утечка ЭМК через скомпрометированную учётную запись**

## **Описание угрозы**
Учётные данные врача украдены через фишинг. Злоумышленник входит в систему и массово выгружает тысячи электронных медицинских карт (ЭМК).

**Последствие:** Разглашение врачебной тайны 5000+ пациентов, иски, штрафы.

## **Наше решение**
- UEBA (Аналитика Поведения Пользователей и Сущностей)
- Ограничение на массовую выгрузку
- DLP (Предотвращение Утечек Данных) с контролем каналов
- Повторная аутентификация для чувствительных операций

---

### **Сценарий атаки БЕЗ защиты**

```mermaid
flowchart LR
    subgraph ATTACK["АТАКА БЕЗ ЗАЩИТЫ"]
        direction LR
        
        PHISH["Фишинг / Кейлоггер"] --> CREDS["Кража учётных данных врача"]
        
        CREDS --> LOGIN["Вход в РМИС от имени врача"]
        
        LOGIN --> EXPORT["Массовая выгрузка ЭМК тысячи записей"]
        
        EXPORT --> ENCRYPT["Шифрование архива"]
        
        ENCRYPT --> SEND["Отправка через мессенджер или облако"]
        
        SEND --> LEAK["КРИЗИС: Данные 5000+ пациентов в открытом доступе"]
    end
    
    style ATTACK fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style PHISH fill:#ff9999,stroke:#cc0000
    style CREDS fill:#ff9999,stroke:#cc0000
    style LOGIN fill:#ff6666,stroke:#cc0000
    style EXPORT fill:#ff3333,stroke:#990000
    style ENCRYPT fill:#ff3333,stroke:#990000
    style SEND fill:#cc0000,stroke:#660000
    style LEAK fill:#990000,stroke:#660000,color:#fff
```

**Что происходит:** Злоумышленник действует от имени легального пользователя, без ограничений выгружает данные и отправляет наружу.

---

### **Сценарий атаки С защитой**

```mermaid
flowchart LR
    subgraph DEFENSE["АТАКА С ЗАЩИТОЙ"]
        direction LR
        
        PHISH["Фишинг / Кейлоггер"] --> CREDS["Кража учётных данных врача"]
        
        CREDS --> LOGIN["Вход в РМИС от имени врача"]
        
        LOGIN --> EXPORT["Попытка массовой выгрузки"]
        
        EXPORT --> LIMIT{"Лимит на выгрузку превышен?"}
        LIMIT -->|ДА| BLOCK1["Выгрузка ЗАБЛОКИРОВАНА алерт в SOC"]
        LIMIT -->|НЕТ| TIME{"Нерабочее время?"}
        
        TIME -->|ДА| REAUTH{"Повторная аутентификация MFA"}
        TIME -->|НЕТ| PROCEED["Выгрузка в пределах нормы"]
        
        REAUTH -->|НЕТ| BLOCK2["Доступ ОТКЛОНЁН"]
        REAUTH -->|ДА| DLP["Данные через DLP"]
        
        PROCEED --> DLP
        
        DLP --> CHANNEL{"Запрещённый канал? мессенджер/облако"}
        CHANNEL -->|ДА| BLOCK3["Отправка ЗАБЛОКИРОВАНА"]
        CHANNEL -->|НЕТ| UEBA{"UEBA: аномалия поведения?"}
        
        UEBA -->|ДА| BLOCK4["Сессия прервана расследование"]
        UEBA -->|НЕТ| WORK["Легальная работа врача"]
        
        BLOCK1 --> SAFE["УТЕЧКА ПРЕДОТВРАЩЕНА"]
        BLOCK2 --> SAFE
        BLOCK3 --> SAFE
        BLOCK4 --> SAFE
        WORK --> SAFE
    end
    
    style DEFENSE fill:#e6ffe6,stroke:#009900,stroke-width:3px
    style PHISH fill:#ffcccc,stroke:#cc0000
    style CREDS fill:#ffcccc,stroke:#cc0000
    style LOGIN fill:#ffe699,stroke:#cc9900
    style EXPORT fill:#ffe699,stroke:#cc9900
    style LIMIT fill:#99ccff,stroke:#0066cc
    style BLOCK1 fill:#99ff99,stroke:#009900
    style TIME fill:#99ccff,stroke:#0066cc
    style REAUTH fill:#99ccff,stroke:#0066cc
    style BLOCK2 fill:#99ff99,stroke:#009900
    style PROCEED fill:#ccffcc,stroke:#009900
    style DLP fill:#99ccff,stroke:#0066cc
    style CHANNEL fill:#99ccff,stroke:#0066cc
    style BLOCK3 fill:#99ff99,stroke:#009900
    style UEBA fill:#99ccff,stroke:#0066cc
    style BLOCK4 fill:#99ff99,stroke:#009900
    style WORK fill:#99ff99,stroke:#009900
    style SAFE fill:#009900,stroke:#006600,color:#fff,stroke-width:2px
```

**Где остановили:**
1. **Лимиты на выгрузку** — нельзя выгрузить больше нормы за раз
2. **Повторная MFA (Многофакторная Аутентификация)** — в нерабочее время требуется дополнительное подтверждение
3. **DLP (Предотвращение Утечек Данных)** — блокирует отправку через запрещённые каналы
4. **UEBA (Аналитика Поведения Пользователей и Сущностей)** — аномальное поведение пользователя заметно и блокируется

---

# **H5. Подмена медицинских изображений в PACS**

## **Описание угрозы**
Злоумышленник получает доступ к серверу PACS (Система Архивации и Передачи Медицинских Изображений) и заменяет DICOM (Стандарт Медицинских Изображений) файлы на модифицированные изображения (удаляет патологии или добавляет ложные находки).

**Последствие:** Неверный диагноз, неправильное лечение, потеря времени для онкобольных.

## **Наше решение**
- Контроль целостности DICOM (Стандарт Медицинских Изображений) через хеширование
- Журнал всех операций с изображениями
- Разделение прав: рентгенолог загружает, диагност только читает
- Криптографическое подписывание заключений

---

### **Сценарий атаки БЕЗ защиты**

```mermaid
flowchart LR
    subgraph ATTACK["АТАКА БЕЗ ЗАЩИТЫ"]
        direction LR
        
        ACCESS["Доступ к PACS через уязвимость или кражу УЗ"] --> SEARCH["Поиск целевых исследований"]
        
        SEARCH --> REPLACE["Замена DICOM-файлов на модифицированные"]
        
        REPLACE --> META["Сохранение метаданных для маскировки"]
        
        META --> DOCTOR["Врач-диагност получает фальсификат"]
        
        DOCTOR --> DIAGNOSE["Неверный диагноз"]
        
        DIAGNOSE --> TREAT["Неправильное лечение или отказ от операции"]
        
        TREAT --> CRISIS["КРИЗИС: Упущенное время прогрессирование болезни"]
    end
    
    style ATTACK fill:#ffe6e6,stroke:#cc0000,stroke-width:3px
    style ACCESS fill:#ff9999,stroke:#cc0000
    style SEARCH fill:#ff9999,stroke:#cc0000
    style REPLACE fill:#ff3333,stroke:#990000
    style META fill:#ff3333,stroke:#990000
    style DOCTOR fill:#ff6666,stroke:#cc0000
    style DIAGNOSE fill:#cc0000,stroke:#660000
    style TREAT fill:#cc0000,stroke:#660000
    style CRISIS fill:#990000,stroke:#660000,color:#fff
```

**Что происходит:** Злоумышленник незаметно подменяет снимки, врач ставит диагноз по фальсифицированным данным.

---

### **Сценарий атаки С защитой**

```mermaid
flowchart LR
    subgraph DEFENSE["АТАКА С ЗАЩИТОЙ"]
        direction LR
        
        ACCESS["Доступ к PACS через уязвимость или кражу УЗ"] --> SEARCH["Поиск целевых исследований"]
        
        SEARCH --> REPLACE["Попытка замены DICOM"]
        
        REPLACE --> HASH{"Контроль целостности по хешу?"}
        HASH -->|НЕТ| BLOCK1["Файл ОТКЛОНЁН хеш не совпадает"]
        HASH -->|ДА| LOG["Журнал операций"]
        
        LOG --> RECORD["Запись: Кто, когда, какое действие"]
        
        RECORD --> RIGHTS{"Разделение прав"}
        RIGHTS -->|Рентгенолог| UPLOAD["Загрузка разрешена"]
        RIGHTS -->|Диагност| READONLY["Только чтение"]
        RIGHTS -->|Другое| BLOCK2["Доступ ЗАПРЕЩЁН"]
        
        UPLOAD --> SIGN{"Подпись заключения УКЭП?"}
        SIGN -->|НЕТ| BLOCK3["Заключение не действительно"]
        SIGN -->|ДА| ANOMALY{"Аномалия в метаданных DICOM?"}
        
        ANOMALY -->|ДА| BLOCK4["Алерт в SOC проверка"]
        ANOMALY -->|НЕТ| DOCTOR["Врач получает проверенные данные"]
        
        READONLY --> DOCTOR
        
        BLOCK1 --> SAFE["ПОДМЕНА ПРЕДОТВРАЩЕНА"]
        BLOCK2 --> SAFE
        BLOCK3 --> SAFE
        BLOCK4 --> SAFE
        DOCTOR --> SAFE
    end
        
    style DEFENSE fill:#e6ffe6,stroke:#009900,stroke-width:3px
    style ACCESS fill:#ffcccc,stroke:#cc0000
    style SEARCH fill:#ffe699,stroke:#cc9900
    style REPLACE fill:#ffe699,stroke:#cc9900
    style HASH fill:#99ccff,stroke:#0066cc
    style BLOCK1 fill:#99ff99,stroke:#009900
    style LOG fill:#ccffcc,stroke:#009900
    style RECORD fill:#ccffcc,stroke:#009900
    style RIGHTS fill:#99ccff,stroke:#0066cc
    style UPLOAD fill:#99ffcc,stroke:#009966
    style READONLY fill:#99ffcc,stroke:#009966
    style BLOCK2 fill:#99ff99,stroke:#009900
    style SIGN fill:#99ccff,stroke:#0066cc
    style BLOCK3 fill:#99ff99,stroke:#009900
    style ANOMALY fill:#99ccff,stroke:#0066cc
    style BLOCK4 fill:#99ff99,stroke:#009900
    style DOCTOR fill:#99ff99,stroke:#009900
    style SAFE fill:#009900,stroke:#006600,color:#fff,stroke-width:2px
```

**Где остановили:**
1. **Контроль хеша** — изменённый файл не пройдёт проверку целостности
2. **Журнал операций** — все действия записываются (кто, когда, что)
3. **Разделение прав** — диагност не может загружать, только читать
4. **Подпись заключений УКЭП (Усиленная Квалифицированная Электронная Подпись)** — без подписи заключение не действительно
5. **Аномалии метаданных DICOM (Стандарт Медицинских Изображений)** — несоответствия заметны

---

## **Сводная таблица для презентации**

| Угроза | Критичность | Где остановили | Ключевые меры |
|--------|-------------|----------------|---------------|
| **H1 Ransomware** | Критическая | EDR, Сегментация, PAM, Диод | 4 уровня защиты |
| **H2 Подрядчик** | Высокая | MFA, Заявка, Сегмент, Мониторинг | 4 уровня защиты |
| **H3 Цепочка поставки** | Высокая | УКЭП, Хеш, Стенд, Мониторинг | 4 уровня защиты |
| **H4 Утечка ЭМК** | Высокая | Лимиты, MFA, DLP, UEBA | 4 уровня защиты |
| **H5 Подмена PACS** | Средняя | Хеш, Журнал, Права, Подпись | 5 уровней защиты |

---
