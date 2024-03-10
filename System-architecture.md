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
    }

    Enterprise_Boundary(auth, "auth-service") { 
      System(auth, "Authorization service", "Login and permission management for members")
      Person(admin, "Admin", "Admin for member management")
    }
  }

Rel(shopkeeper, store, "uses")
Rel(member, oms_frontend, "manage own demands")
Rel(inkop, oms_frontend, "view demands and manage orders")
```