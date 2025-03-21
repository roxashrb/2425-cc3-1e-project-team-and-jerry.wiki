```mermaid
---
Title: Hotel Reservation System
---
classDiagram
    class Client {
        -String clientType
        -String clientName
        -int clientId
    }

    Client --|> Manager
    class Manager {
        +getReservationRequest()
    }

    Client --|> Customer
    class Customer {
        +postReservationRequest()
    }

    class Rooms {
        -String hotelName
        -int roomNumber
        -double roomPrice
        -String roomType
    }

    class FileHelper {
        <<<interface>>>
        +saveToFile()
        +loadFromFile()
    }

    class Main {
    }
```