C4Context
    title System Context diagram for Ekolivs Ordering Management System

    Enterprise_Boundary(ekolivs, "Ekolivs") {
        Person_Ext(customer, "Customer", "A customer of Ekolivs")
        Person(member, "Member", "A member of Ekolivs")
        Person(shopkeeper, "Shopkeeper", "A shopkeeper of Ekolivs")
        Person(inkop, "Inköp", "A member of the Inköp team")

        Enterprise_Boundary(oms, "Odering Management System") {
            System(store, "Store App", "PWA on iPad in store")
            Person(admin, "Admin", "Admin of the OMS")
        }

    }


Rel(shopkeeper, store, "uses")

