```mermaid
C4Context
  title System Context diagram for Ekolivs Ordering Management System
  Enterprise_Boundary(ekolivs, "Ekolivs") {
    Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
    Person(member, "Member", "A member of Ekolivs")
    Person(inkop, "Inköp", "A member of the Inköp team")
    Person_Ext(customer, "Customer", "A customer of Ekolivs")

    Enterprise_Boundary(oms, "Order Management System") { 
      System(store, "Store App", "PWA on iPad in store")
      System(oms_frontend, "OMS Frontend", "Website to interact with OMS")
      System(order_service, "Order service", "Manage orders")
      SystemDb_Ext(oms_db, "NoSQL DB", "Firestore DB for OMS")
      System(product_service, "Product service", "Manages stock and supplier")
      System(demand_service, "Demand service", "Manage demands")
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

Rel(shopkeeper, store, "")
Rel(member, oms_frontend, "")
Rel(inkop, oms_frontend, "")

Rel(product_service, zettle, "")
Rel(demand_service, slack, "")
Rel(order_service, slack, "")
Rel(order_service, gmail, "")
```