A demand is given by a member.

A demand position has one of the statuses, as they can differ between the demand positions.
If statuses can be grouped, they will also be updated on the demand on top-level.

| Demand status | Description |
| --- | --- |
| Demand received | Member has sent in a demand. |
| Demand accepted / rejected | Inköp determines if the demand can be fulfilled and gives preferably a date for the member when it will be ordered. |
| Order sent | Demand has become a part of an order. |
| Order received | The order has been received in general, but might not contain all items we've ordered exactly. |
| Demand fulfilled | The order contained the demand, so it has been fulfilled and can be collected. If it's not completely fulfilled, Inköp will determine to which degree and inform the member. |
| Demand collected | The member has collected the order. |

A demand has a lifetime, of max. 3 months afterwards it will be autoclosed.

## Structure of demand

| Demand | | | DemandArticle | |
| --- | --- | --- | --- | --- |
| id | uuid | | id | uuid |
| articles | DemandArticle[] | | demandID | Demand['ID'] |
| creationDate | Date | | productId | Product['ID'] |
| fulfilmentDate | Date | | amount | int |
| member | string (e-mail) | | position | int |
| | | | status | DemandStatus |
| | | | fulfilmentDate | Date |
| | | | creationDate | Date |