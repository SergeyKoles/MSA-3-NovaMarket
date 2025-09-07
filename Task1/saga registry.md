|         **Этап**         | **Тип события** | **Название**      |
|:------------------------:|:----------------|:------------------|
|       Заказ создан       | domain	         | OrderCreate       |
|   Товар зарезервирован   | domain	         | ItemReserved      |
|      Ошибка резерва      | failure         | ItemReservedFaild |
|      Заказ оплачен       | domain	         | PaymentSucceded   |
|     Платеж не прошел     | failure         | PaymentFaild      |
|     Возврат средств      | compensation    | RefundSucceded    |
| Заказ передан в доставку | domain	         | OrderDeliverred   |
|    Заказ не доставлен    | failure         | DeliveryFaild     |
|     Возврат средств      | compensation    | RefundSucceded    |
|    Начисление бонусов    | compensation    | AddBonuses        |