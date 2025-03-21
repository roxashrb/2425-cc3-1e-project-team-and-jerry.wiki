```mermaid
---
Title: Hotel Reservation System
---
classDiagram
    class Client {
        -String clientType
        -String clientName
    }

    Client --|> Manager
    class Manager {
        +getReservationRequest()
    }

    Client --|> Customer
    class Customer {
        -int phoneNumber
        +postReservationRequest()
    }

    class Room {
        -String hotelName
        -int roomNumber
        -double roomPrice
        -boolean roomIsReserved
    }

    class FileHelper {
        <<interface>>
        +saveToFile()
        +loadFromFile()
    }

    class Main {
    }
```