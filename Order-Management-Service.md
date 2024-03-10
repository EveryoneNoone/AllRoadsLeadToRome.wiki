## Компоненты Order Management Service

- **API Endpoint:** Конечные точки API, через которые происходят операции создания заказа, обновления его статуса, получения информации о заказах и их управления.

- **Order Processor:** Компонент, отвечающий за обработку операций с заказами, включая логику валидации и выполнения бизнес-правил.

- **Inventory Management:** Система управления инвентарем, интегрированная с Order Management для отслеживания наличия товаров и обновления их статусов в соответствии с заказами.

- **Database (PostgreSQL):** База данных для хранения информации о заказах, клиентах, товарах, статусах заказов и инвентаре.

- **Logging and Monitoring:** Компоненты для логирования действий в сервисе и мониторинга его состояния, что обеспечивает возможность отслеживания операций и быстрого реагирования на проблемы.

## Схема базы данных
Таблицы:

Orders - информация о заказах.
```
OrderId (PK)
CustomerId (FK)
DriverId (FK, nullable)
Status (NEW, ACCEPTED, IN_TRANSIT, DELIVERED, CANCELLED)
CreatedAt
UpdatedAt
DeliveryAddress
PickupAddress
EstimatedDeliveryTime
```

Customers - информация о заказчиках.
```
CustomerId (PK)
Name
Email
Phone
```

Drivers - информация о водителях.
```
DriverId (PK)
Name
Email
Phone
IsAvailable
```

OrderItems - детали заказа (товары/услуги).
```
OrderItemId (PK)
OrderId (FK)
ProductId (FK)
Quantity
PricePerItem
```