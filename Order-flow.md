Process how we create, sent and receive an order and handle it's contents.

These are the statuses of an order:

| Order status | Description |
| --- | --- |
| Order in draft | Preparing the order as draft version that contains what we're planning to send in as order. |
| Order sent | Order has been finalized and sent to supplier. |
| Order accepted / rejected | Supplier has confirmed or rejected order and will provide an expected delivery date. |
| Order received | The order has been received, but might not contain all items we've ordered exactly. |

## Data structure of order

| Order | | | OrderPosition | |
| --- | --- | --- | --- | --- |
| id | uuid | | id | uuid |
| orderPositions | OrderPosition[] | | productId | Product['ID'] |
| creationDate | Date | | productName | string |
| fulfilmentDate | Date | | position | int |
| status | OrderStatus | | | |
| supplier | string | | | |

## Flow from Demand to Order

![Demand-Order-flow-2025-11-30-2137](https://github.com/user-attachments/assets/d1171f8d-91eb-4d83-9671-f93ac9cbbbdd)
