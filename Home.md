Ekolivs order management system to simplify ordering process for members.

# Scope V1

First version of the ordering management system.

## Goals
- enable users to voice their demand
- enable users to see if their demand resulted in an order
- enable users to see the status of that order
- enable Inköp team to see current demand
- enable Inköp team to submit orders
- support shopkeepers with the order workflow for customers
- visibility of open, ongoing and closed orders
- link products to suppliers to offer an easier ordering workflow

## MVP

- OMS UI behind authentication
- role based permissions system
- user account integration with fibery (?)
- messaging system
  - order updates via slack
  - order updates via email
- user area to enter demand and see status of demand
- Zettle API integration
  - read products, stock and price
- Inköp area to view orders
  - order list page
  - order details page that shows status, estimated arrival, history and communication to suppliers for that order
  - order submit page to template emails to suppliers

# Ideas
- demand queue system
  - FIFO priority for demand of users and products in stock

# Rough UX sketch

![Ekolivs-OMS-UX-2026-04-12-2132](https://github.com/user-attachments/assets/54c3e50f-1671-438b-9d24-1950b355ae51)
