```mermaid
---
Title: Hotel Reservation System
---
classDiagram
    class Client {
        -String ClientType
    }

    Client --|> Manager
    class Manager {
        +fetchReservationRequest()
    }

    Client --|> Customer
    class Customer {
        +senReservationRequest()
    }

    Manager --* Rooms
    class Rooms {
        -String roomHotel
        -int roomNumber
        -double roomPrice
        -String roomType
    }

    class Main {
    }
```