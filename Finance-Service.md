## Компоненты Finance Service

1. **API Endpoint:** Конечные точки API, через которые осуществляются операции с финансами, такие как оплата заказов, обработка возвратов и генерация финансовых отчетов. 
2. **Payment Processor:** Компонент для обработки платежных операций, взаимодействующий с внешними платежными системами или банковскими сервисами.
3. **Refund Manager:** Управление процессом возвратов, включая логику и правила обработки возвратных операций.
4. **Financial Reporting:** Генерация финансовых отчетов, анализ доходов и расходов, предоставление статистических данных.
5. **Database (PostgreSQL):** База данных, хранящая информацию о транзакциях, платежах, возвратах и отчетах.
6. **Logging and Monitoring:** Логирование операций и мониторинг состояния финансовых сервисов для обеспечения надежности и доступности.

## Вариант асинхронной логики с “заглушкой”
![image](https://github.com/EveryoneNoone/AllRoadsLeadToRome/assets/21961404/f7a88330-449f-4350-928f-b9c9bc4e5f26)

### Объяснение процесса: 
1. Заказчик отправляет запрос на создание счета через API Gateway.
2. API Gateway перенаправляет запрос в Finance Service, который синхронно создает счет и сохраняет его в PostgreSQL DB.
3. После создания счета Заказчик инициирует его оплату, что также обрабатывается через API Gateway и Finance Service.
4. Finance Service публикует запрос на оплату в RabbitMQ, который асинхронно передается в Payment Stub - заглушку, имитирующую внешнюю платежную систему.
5. После искусственной задержки Payment Stub подтверждает оплату, отправляя сообщение обратно в RabbitMQ.
6. Finance Service получает асинхронное подтверждение оплаты из RabbitMQ и обновляет статус счета в базе данных.
7. После успешного обновления статуса счета, Finance Service уведомляет API Gateway и, в свою очередь, Заказчика об успешной оплате асинхронно.

## Схема базы данных

### Таблицы:

Transactions - финансовые транзакции.
```
TransactionId (PK)
OrderId (FK)
CustomerId (FK)
Amount
TransactionType (PAYMENT, REFUND)
Status (PENDING, COMPLETED, FAILED)
CreatedAt
UpdatedAt
```

PaymentDetails - детали платежей.
```
PaymentDetailId (PK)
TransactionId (FK)
PaymentMethod (CREDIT_CARD, PAYPAL, ETC)
ProviderTransactionId
PaymentStatus
```

Refunds - информация о возвратах.
```
RefundId (PK)
TransactionId (FK)
Amount
Reason
Status (REQUESTED, APPROVED, DENIED)
CreatedAt
ProcessedAt
```

Accounts - учетные записи пользователей для обработки финансовых операций.
```
AccountId (PK)
CustomerId (FK)
Balance
CreatedAt
UpdatedAt
```

FinancialRecords - финансовая отчетность.
```
RecordId (PK)
Type (INCOME, EXPENSE)
Amount
Description
TransactionId (FK, nullable)
Date
```

### Описание полей:
TransactionId, PaymentDetailId, RefundId, AccountId, RecordId - уникальные идентификаторы записей.

OrderId, CustomerId - идентификаторы заказа и заказчика, соответственно.

Amount - сумма транзакции или возврата.

TransactionType - тип транзакции (оплата или возврат).

Status - статус транзакции, возврата или записи в учетной книге.

CreatedAt, UpdatedAt, ProcessedAt - временные метки создания, обновления и обработки.

PaymentMethod - метод оплаты.

ProviderTransactionId - идентификатор транзакции, предоставленный платежным провайдером.

PaymentStatus - статус платежа.

Reason - причина возврата.

Balance - текущий баланс учетной записи пользователя.

Type - тип финансовой записи (доход или расход).

Description - описание финансовой операции или записи.