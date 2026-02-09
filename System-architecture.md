## Representation of the OMS Ekolivs
Let's represent first the context of the system at the bird's eyes

```mermaid
C4Context
   title Bird's-eye view of the Ekolivs Order Management System

   Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
   Person(member, "Member", "A member of Ekolivs")
   Person(inkop, "Inköp", "A member of the Inköp team")
   Person_Ext(customer, "Customer", "A customer of Ekolivs")

   System(oms, "Ekolivs Order Management System", "Allows Ekolivs members/customers <br/>to order Ekolivs Products")
   
   System_Ext(electronic_message, "Messaging System", "Gmail")
   System_Ext(instant_message, "Instant Messaging System", "Slack")
   System_Ext(pos,"Point of Sale System", "Zettle")
   System_Ext(auth_system,"Authentication/Authorization System", "Internal system")

Rel(shopkeeper, oms, "Manages daily transactions")
Rel(member, oms, "Makes orders")
Rel(inkop, oms, "Manages orders and deliveries")
Rel(customer, oms, "Makes orders")

Rel(oms, electronic_message, "Sends email")
Rel(oms, instant_message, "uses for internal communication")
Rel(oms, pos, "uses to manage sales")
Rel(oms, auth_system, "uses to authenticate and authorize system users")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1") 
UpdateRelStyle(shopkeeper, oms, $offsetX="-90", $offsetY="-20")
UpdateRelStyle(customer, oms, $offsetX="-40", $offsetY="20")
UpdateRelStyle(oms, electronic_message, $offsetX="-35", $offsetY="-10")
UpdateRelStyle(oms, instant_message, $offsetX="-90", $offsetY="-20")
UpdateRelStyle(oms, auth_system, $offsetX="-90", $offsetY="-30")
```

## Representation of the main sub-systems

```mermaid
    C4Container
      title Container view of the Ekolivs OMS
      Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
      Person(member, "Member", "A member of Ekolivs")
      Person(inkop, "Inköp", "A member of the Inköp team")
      Person_Ext(customer, "Customer", "A customer of Ekolivs")
      Container_Boundary(Ekolivs, "Ekolivs OMS") {
        Container(SPA, "Single-Page App", "Javascript, NextJS, Typescript", "Provides all the functionalities to customers via web browser")
        Container(web_app, "API Application", "Golang, GRPC", "Delivers the content required by customers to manage orders")
        ContainerDb(database, "Google Firestore", "NoSQL database", "Stores all inf related to the orders, demands, and etc...") 
      }

      System_Ext(electronic_message, "Messaging System", "Gmail")
      System_Ext(instant_message, "Instant Messaging System", "Slack")
      System_Ext(pos,"Point of Sale System", "Zettle")
      System_Ext(auth_system,"Authentication/Authorization System", "Internal system")

      Rel(shopkeeper, SPA, "Manages daily transactions", "HTTPS")
      Rel(member, SPA, "Makes orders", "HTTPS")
      Rel(inkop, SPA, "Manages orders and deliveries", "HTTPS")
      Rel(customer, SPA, "Makes orders", "HTTPS")

      Rel(SPA, web_app, "get demands, products and orders info", "GRPC")
      Rel(web_app, electronic_message, "Sends email")
      UpdateRelStyle(web_app, electronic_message, $offsetY="-45")
      Rel(web_app, instant_message, "uses for internal communication")
      UpdateRelStyle(web_app, instant_message, $offsetY="-45")
      Rel(web_app, pos, "uses to manage sales")
      UpdateRelStyle(web_app, pos, $offsetY="-45")
      Rel(web_app, auth_system, "uses to authenticate and authorize system users")
      UpdateRelStyle(web_app, auth_system, $offsetY="-45")
      Rel(web_app, database, "read from and writes to")
```


##  Different components(services) 
```mermaid
C4Context
  title System Context diagram for Ekolivs Order Management System
  Enterprise_Boundary(ekolivs, "Ekolivs") {
    Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
    Person(member, "Member", "A member of Ekolivs")
    Person(inkop, "Inköp", "A member of the Inköp team")
    Person_Ext(customer, "Customer", "A customer of Ekolivs")

    Enterprise_Boundary(oms, "Order Management System") {
      Enterprise_Boundary(oms_frontend, "OMS Frontend") {
        System(oms_store, "Store App", "PWA on iPad in store")
        System(oms_website, "OMS Frontend", "Website to interact with OMS")
      }

      Enterprise_Boundary(oms_backend, "OMS Backend") {
        SystemDb_Ext(oms_db, "NoSQL DB", "Firestore DB for OMS")
        System(order_service, "Order service", "Manage orders")
        System(demand_service, "Demand service", "Manage demands")
        System(product_service, "Product service", "Manages stock and supplier")
      }
    }

    Enterprise_Boundary(ext, "External Systems") {
      System_Ext(gmail, "Gmail", "External messaging system")
      System_Ext(slack, "Slack", "Internal messaging system")
      System_Ext(zettle, "Zettle", "POS system")
    }

    Enterprise_Boundary(auth, "Authorization and Authentication") { 
      System(auth, "Authorization service", "Login and permission management for members")
      Person(admin, "Admin", "Admin for member management")
    }
  }

Rel(shopkeeper, oms_store, "")
Rel(member, oms_website, "")
Rel(inkop, oms_website, "")

Rel(product_service, zettle, "")
Rel(demand_service, slack, "")
Rel(order_service, slack, "")
Rel(order_service, gmail, "")
```
## Communication between services
![image](https://github.com/user-attachments/assets/37703b96-f28d-4282-9793-94a4779b39f6)




