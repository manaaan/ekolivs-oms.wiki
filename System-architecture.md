```mermaid
C4Context
  title System Context diagram for Ekolivs Ordering Management System
  Enterprise_Boundary(ekolivs, "Ekolivs") {
    Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
    Person_Ext(customer, "Customer", "A customer of Ekolivs")
    Person(member, "Member", "A member of Ekolivs")
    Person(inkop, "Inköp", "A member of the Inköp team")

    Enterprise_Boundary(oms, "oms") { 
      System(store, "Store App", "PWA on iPad in store")
      System(oms_frontend, "OMS Frontend", "Website to interact with OMS")
      System(order_service, "Order service", "Manage orders")
      SystemDb_Ext(oms_db, "NoSQL DB", "Firestore DB for OMS")
      System(demand_service, "Demand service", "Manage demands")
    }

    Enterprise_Boundary(ext, "external") {
      System_Ext(gmail, "Gmail", "External messaging system")
      System_Ext(slack, "Slack", "Internal messaging system")
      System_Ext(zettle, "Zettle", "POS system")
    }

    Enterprise_Boundary(auth, "auth-service") { 
      System(auth, "Authorization service", "Login and permission management for members")
      Person(admin, "Admin", "Admin for member management")
    }
  }

Rel(shopkeeper, store, "uses")
Rel(member, oms_frontend, "manage own demands")
Rel(inkop, oms_frontend, "view demands and manage orders")

Rel(demand_service, oms_db, "")
Rel(order_service, oms_db, "")

Rel(auth, demand_service, "")
Rel(auth,order_service, "")

BiRel(oms_frontend, demand_service, "")
BiRel(oms_frontend, order_service, "")

Rel(demand_service, slack, "posts")
Rel(order_service, slack, "posts")
Rel(order_service, zettle, "updates stock")
Rel(order_service, gmail, "sends / read mail")      
UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="2")
```