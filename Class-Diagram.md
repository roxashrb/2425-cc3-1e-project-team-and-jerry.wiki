```mermaid
---
Title: Hotel Reservation System
---
classDiagram
    class Client {
        -String ClientType
    }

    Client --|> Manager
    class Hotel {
    }

    Client --|> Customer
    class Customer {
        +reserveRequest()
    }

    Manager --* Rooms
    class Rooms {
        -int roomHotelId
        -int roomNumber
        -double roomPrice
        -String roomType
    }

    class LoginHelper {
        -int userId
        -String userName
        -String userToken
        +login()
        +logout()
    }

    class ReservationHelper {
        <<<interface>>>
        +reserveRoom()
    }

    class Main {
    }
```