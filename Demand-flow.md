A demand is given by a member.

A demand has one of the statuses:

1. Demand received
2. Demand accepted / rejected
3. Order sent
4. Order received

   The order has been received in general, but might not contain all items we've ordered exactly.
5. Demand fulfilled

   The order contained the demand, so it has been fulfilled and can be collected.
6. Demand collected

   The member has collected the order.

A demand has a lifetime, of max. 3 months afterwards it will be autoclosed.

## Structure of demand

| Demand | | | DemandStatus | |
| --- | --- | --- | --- | --- |
| id | uuid | | id | uuid |
| demandPositions | DemandPosition[] | | productId | Product['ID'] |
| creationDate | Date | | count | int |
| fulfilmentDate | Date | | position | int |
| status | DemandStatus | | | |