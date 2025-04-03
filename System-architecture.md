```mermaid
C4Context
  title System Context diagram for Ekolivs Ordering Management System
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

