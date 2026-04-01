# Задание 1. Карта IT-ландшафта и схема интеграции приложений

## 1. Карта IT-ландшафта (Business Capability Map)

Матрица, где строки — элементы организационной структуры, колонки — бизнес-возможности второго уровня.

| Подразделение | Обслуживание клиентов | Открытие депозитов | Открытие кредитов | Управление ставками | Обработка заявок | Продажи через кол-центр |
|---------------|----------------------|--------------------|--------------------|---------------------|------------------|------------------------|
| **Отделения (фронт-офис)** | Сайт, АБС | АБС, Excel, email | АБС | ❌ | ❌ | ❌ |
| **Управление IT** | Интернет-банк, Сайт | АБС, СМС-шлюз | Кредитный конвейер, Скоринг | ❌ | Кредитный конвейер | ❌ |
| **Депозиты (бэк-офис)** | ❌ | АБС, Excel, email | ❌ | Excel, email | ❌ | ❌ |
| **Кредиты (бэк-офис)** | ❌ | ❌ | Кредитный конвейер | ❌ | Кредитный конвейер | ❌ |
| **Кол-центр банка** | Система кол-центра | Система кол-центра → АБС | ❌ | ❌ | ❌ | Система кол-центра |
| **Партнёрский кол-центр** | Внешняя система | ❌ | ❌ | ❌ | ❌ | Готовые скрипты |
| **Команда цифровой трансформации** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

## 2. Схема интеграции приложений

```mermaid
flowchart TB
    subgraph FrontOffice["Фронт-офис"]
        Client[Клиент]
        Office[Сотрудник отделения]
    end
    
    subgraph Bank["Банк «Стандарт»"]
        subgraph Online["Онлайн-каналы"]
            Site[Сайт<br/>PHP/React.js]
            IB[Интернет-банк<br/>ASP.NET MVC/MS SQL]
        end
        
        subgraph ABS["АБС (ядро)"]
            ABS_DB[(Oracle DB<br/>PL/SQL)]
            ABS_Client[Десктоп клиент<br/>Delphi]
        end
        
        subgraph Credit["Кредитные системы"]
            Conveyor[Кредитный конвейер<br/>Camunda/Oracle]
            Scoring[Система скоринга<br/>Python/PostgreSQL]
        end
        
        subgraph CallCenter["Кол-центр"]
            CC_System[Система кол-центра<br/>Java/React/PostgreSQL]
            CC_Operator[Оператор]
        end
        
        SMS_Gate[СМС-шлюз]
    end
    
    subgraph External["Внешние системы"]
        PartnerCC[Партнёрский кол-центр]
        CreditBureau[Бюро кредитных историй]
    end
    
    Client -->|Прямой визит| Office
    Client -->|Использует| Site
    Client -->|Использует| IB
    
    IB -->|Прямой доступ к БД| ABS_DB
    Site -->|Только маркетинг| ABS_DB
    
    Office -->|Работает в| ABS_Client
    Office -->|Email| ABS_Client
    
    CC_Operator -->|Использует| CC_System
    CC_System -->|Передача обращений| ABS_DB
    CC_System -->|Вызов| SMS_Gate
    
    ABS_DB -->|"Раз в сутки (БД)"| Conveyor
    Conveyor -->|API| Scoring
    Scoring -->|API| CreditBureau
    Scoring -->|Запрос данных| ABS_DB
    
    PartnerCC -->|Готовые скрипты| CC_Operator
```

## 3. Кредитный процесс (текущий)
```mermaid
sequenceDiagram
    participant Client as Клиент
    participant Office as Сотрудник отделения
    participant ABS as АБС (Oracle)
    participant Conveyor as Кредитный конвейер<br/>(раз в сутки)
    participant Scoring as Система скоринга
    participant Bureau as Бюро кредитных историй
    
    Client->>Office: Приходит в отделение
    Office->>ABS: Оформляет заявку
    Note over ABS: Заявка сохранена
    
    loop Раз в сутки
        ABS->>Conveyor: Передача заявок (БД)
    end
    
    Conveyor->>Scoring: API-вызов скоринга
    Scoring->>Bureau: Запрос истории (онлайн)
    Bureau-->>Scoring: Данные
    Scoring->>ABS: Запрос истории платежей
    ABS-->>Scoring: Данные
    Scoring-->>Conveyor: Результат скоринга
    
    Note over Conveyor: Сотрудник кредитного отдела принимает решение
    
    loop Раз в сутки
        Conveyor->>ABS: Передача статуса и одобрения
    end
    
    ABS->>Office: Зачисление средств
    Office-->>Client: Выдача кредита
```

## Проблемы текущего процесса:
* Пакетная передача заявок (раз в сутки) — невозможна онлайн-обработка
* Ручной расчёт ставок по депозитам в Excel
* Прямой доступ интернет-банка к БД АБС — риск перегрузки