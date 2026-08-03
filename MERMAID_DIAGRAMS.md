# Hotel Management System - Mermaid Diagrams

## 1. ER DIAGRAM (Entity Relationship Diagram)

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ PAYMENTS : processes
    HOTEL_ROOMS ||--o{ BOOKINGS : has
    HOTEL_ROOMS ||--o{ ROOM_AMENITIES : contains
    HOTEL_ROOMS ||--o{ REVIEWS : receives
    AMENITIES ||--o{ ROOM_AMENITIES : "used in"
    ACCOUNTS ||--|| USERS : manages
    BOOKINGS ||--o{ PAYMENTS : "paid by"
    BOOKINGS ||--o{ INVOICES : generates
    USERS ||--o{ FAVORITES : saves

    USERS {
        int UserId PK
        string Email UK
        string FirstName
        string LastName
        string PhoneNumber
        datetime CreatedAt
        datetime UpdatedAt
        string ProfilePicture
        string PasswordHash
    }

    HOTEL_ROOMS {
        int RoomId PK
        string RoomNumber UK
        string RoomType
        decimal PricePerNight
        int Capacity
        string Description
        boolean IsAvailable
        datetime CreatedAt
        datetime UpdatedAt
        string RoomImage
    }

    BOOKINGS {
        int BookingId PK
        int UserId FK
        int RoomId FK
        datetime CheckInDate
        datetime CheckOutDate
        int NumberOfGuests
        decimal TotalPrice
        string BookingStatus
        datetime CreatedAt
        string SpecialRequests
    }

    AMENITIES {
        int AmenityId PK
        string AmenityName UK
        string AmenityIcon
        string Description
    }

    ROOM_AMENITIES {
        int RoomAmenityId PK
        int RoomId FK
        int AmenityId FK
    }

    REVIEWS {
        int ReviewId PK
        int UserId FK
        int RoomId FK
        int Rating
        string Comment
        datetime CreatedAt
        int HelpfulCount
    }

    PAYMENTS {
        int PaymentId PK
        int BookingId FK
        int UserId FK
        decimal Amount
        string PaymentMethod
        string PaymentStatus
        datetime PaymentDate
        string TransactionId
    }

    ACCOUNTS {
        int AccountId PK
        int UserId FK
        string AccountType
        datetime CreatedAt
        boolean IsActive
    }

    INVOICES {
        int InvoiceId PK
        int BookingId FK
        string InvoiceNumber UK
        decimal Total
        datetime IssueDate
        datetime DueDate
        string InvoiceStatus
    }

    FAVORITES {
        int FavoriteId PK
        int UserId FK
        int RoomId FK
        datetime SavedAt
    }
```

---

## 2. WORKFLOW DIAGRAM (Booking Process)

```mermaid
graph TD
    A[Customer Visits Website] --> B[Browse Available Rooms]
    B --> C{Room Selected?}
    C -->|No| B
    C -->|Yes| D[View Room Details & Reviews]
    D --> E{Want to Book?}
    E -->|No| B
    E -->|Yes| F{User Logged In?}
    F -->|No| G[Login/Register]
    G --> H[Fill Booking Details]
    F -->|Yes| H
    H --> I[Select Check-in & Check-out Dates]
    I --> J[Add Special Requests]
    J --> K[Review Booking Summary]
    K --> L{Confirm Booking?}
    L -->|No| H
    L -->|Yes| M[Proceed to Payment]
    M --> N{Payment Method}
    N -->|Credit Card| O[Process Credit Card]
    N -->|Debit Card| P[Process Debit Card]
    N -->|Digital Wallet| Q[Process Digital Wallet]
    O --> R[Validate Payment]
    P --> R
    Q --> R
    R --> S{Payment Successful?}
    S -->|No| T[Show Error Message]
    T --> M
    S -->|Yes| U[Generate Invoice]
    U --> V[Send Confirmation Email]
    V --> W[Update Room Availability]
    W --> X[Create Booking Record]
    X --> Y[Redirect to Booking Confirmation Page]
    Y --> Z[Customer Downloads Receipt]
    Z --> AA[Booking Complete]
    
    style A fill:#e1f5ff
    style AA fill:#c8e6c9
    style T fill:#ffcdd2
    style M fill:#fff9c4
```

---

## 3. USE CASE DIAGRAM

```mermaid
graph TB
    subgraph "Hotel Management System"
        direction LR
        
        UC1["Browse Rooms"]
        UC2["View Room Details"]
        UC3["Search Rooms"]
        UC4["Make Booking"]
        UC5["Process Payment"]
        UC6["Manage Booking"]
        UC7["Write Review"]
        UC8["View Profile"]
        UC9["Manage Rooms"]
        UC10["Manage Bookings"]
        UC11["Generate Reports"]
        UC12["Manage Users"]
        UC13["Manage Amenities"]
        UC14["Send Notifications"]
    end
    
    Customer["👤 Customer"]
    Admin["👨‍💼 Admin Staff"]
    Manager["🏢 Manager"]
    System["⚙️ System"]
    
    Customer -->|searches & browses| UC1
    Customer -->|views details| UC2
    Customer -->|searches filters| UC3
    Customer -->|books room| UC4
    Customer -->|pays| UC5
    Customer -->|modifies/cancels| UC6
    Customer -->|submits feedback| UC7
    Customer -->|edits info| UC8
    
    Admin -->|adds/removes| UC9
    Admin -->|views/manages| UC10
    Admin -->|generates| UC11
    
    Manager -->|manages| UC12
    Manager -->|configures| UC13
    
    System -->|sends emails| UC14
    System -->|sends SMS| UC14
    
    UC4 -.->|includes| UC5
    UC6 -.->|may include| UC5
    
    style Customer fill:#bbdefb
    style Admin fill:#c8e6c9
    style Manager fill:#ffe0b2
    style System fill:#f8bbd0
```

---

## 4. DATA FLOW DIAGRAM (DFD)

### Level 0 - Context Diagram

```mermaid
graph LR
    Customer["👤 Customer"]
    EmailService["📧 Email Service"]
    PaymentGateway["💳 Payment Gateway"]
    
    Customer <-->|Browse, Book, Pay| System["Hotel Management<br/>System"]
    System -->|Send Confirmations| EmailService
    System <-->|Process Payments| PaymentGateway
    EmailService -->|Notifications| Customer
    PaymentGateway -->|Payment Status| System
    
    style System fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style Customer fill:#f3e5f5
    style EmailService fill:#fff3e0
    style PaymentGateway fill:#e8f5e9
```

### Level 1 - Detailed DFD

```mermaid
graph TD
    Customer["👤 Customer"]
    
    subgraph "Hotel Management System"
        direction TB
        
        UI["User Interface<br/>Layer"]
        Auth["Authentication<br/>Service"]
        RoomService["Room Service"]
        BookingService["Booking Service"]
        PaymentService["Payment Service"]
        NotificationService["Notification Service"]
        Database["Database"]
    end
    
    EmailGW["📧 Email Gateway"]
    PaymentGW["💳 Payment Gateway"]
    
    Customer -->|Login/Register| UI
    UI -->|Credentials| Auth
    Auth -->|Validate| Database
    Auth -->|Token| UI
    
    Customer -->|Search & Filter| UI
    UI -->|Query Rooms| RoomService
    RoomService -->|Fetch Data| Database
    Database -->|Room List| RoomService
    RoomService -->|Display| UI
    
    Customer -->|Select & Book| UI
    UI -->|Booking Request| BookingService
    BookingService -->|Check Availability| Database
    BookingService -->|Create Booking| Database
    Database -->|Booking ID| BookingService
    BookingService -->|Booking Details| UI
    
    UI -->|Payment Info| PaymentService
    PaymentService -->|Process Payment| PaymentGW
    PaymentGW -->|Payment Status| PaymentService
    PaymentService -->|Update Status| Database
    PaymentService -->|Booking Confirmed| BookingService
    
    BookingService -->|Send Confirmation| NotificationService
    NotificationService -->|Email| EmailGW
    EmailGW -->|Confirmation| Customer
    NotificationService -->|Log| Database
    
    Customer -->|Write Review| UI
    UI -->|Review Data| RoomService
    RoomService -->|Store Review| Database
    
    style Customer fill:#e8f5e9
    style UI fill:#bbdefb
    style Auth fill:#c8e6c9
    style RoomService fill:#fff9c4
    style BookingService fill:#ffe0b2
    style PaymentService fill:#f8bbd0
    style NotificationService fill:#e1bee7
    style Database fill:#cfd8dc,stroke:#455a64,stroke-width:2px
    style EmailGW fill:#fff3e0
    style PaymentGW fill:#e8f5e9
```

### Level 2 - Booking Process Data Flow

```mermaid
graph TD
    A["User Selects Room"] --> B["Request to Booking Service"]
    B --> C["Validate User Session"]
    C --> D{Valid?}
    D -->|No| E["Return Error"]
    E --> F["Display Error to User"]
    D -->|Yes| G["Check Room Availability"]
    G --> H["Query Database"]
    H --> I{Available?}
    I -->|No| J["Show Alternative Rooms"]
    I -->|Yes| K["Create Booking Record"]
    K --> L["Generate Invoice"]
    L --> M["Send to Payment Service"]
    M --> N["Initiate Payment Gateway"]
    N --> O["User Completes Payment"]
    O --> P["Payment Gateway Returns Status"]
    P --> Q{Payment Success?}
    Q -->|No| R["Reverse Booking"]
    R --> F
    Q -->|Yes| S["Update Booking Status"]
    S --> T["Update Room Availability"]
    T --> U["Create Payment Record"]
    U --> V["Send Confirmation Email"]
    V --> W["Update Dashboard"]
    W --> X["Show Confirmation Page"]
    
    style A fill:#e3f2fd
    style X fill:#c8e6c9
    style E fill:#ffcdd2
    style J fill:#fff3e0
    style M fill:#f8bbd0
    style S fill:#e1bee7
```

---

## 5. SYSTEM COMPONENTS INTERACTION

```mermaid
graph TB
    subgraph Presentation["🖥️ Presentation Layer"]
        Web["Web UI"]
        Mobile["Mobile App"]
    end
    
    subgraph API["🔌 API Layer"]
        AuthAPI["Auth Controller"]
        RoomAPI["Room Controller"]
        BookingAPI["Booking Controller"]
        PaymentAPI["Payment Controller"]
        ReviewAPI["Review Controller"]
        UserAPI["User Controller"]
    end
    
    subgraph Business["💼 Business Logic Layer"]
        AuthService["Auth Service"]
        RoomService["Room Service"]
        BookingService["Booking Service"]
        PaymentService["Payment Service"]
        ReviewService["Review Service"]
        NotificationService["Notification Service"]
    end
    
    subgraph Data["💾 Data Layer"]
        UserRepo["User Repository"]
        RoomRepo["Room Repository"]
        BookingRepo["Booking Repository"]
        PaymentRepo["Payment Repository"]
        ReviewRepo["Review Repository"]
        Database["PostgreSQL Database"]
    end
    
    subgraph External["🌐 External Services"]
        PaymentGW["Payment Gateway"]
        EmailSvc["Email Service"]
        SMSSvc["SMS Service"]
    end
    
    Web --> AuthAPI
    Web --> RoomAPI
    Web --> BookingAPI
    Web --> ReviewAPI
    Web --> UserAPI
    Mobile --> AuthAPI
    Mobile --> RoomAPI
    Mobile --> BookingAPI
    Mobile --> ReviewAPI
    Mobile --> UserAPI
    
    AuthAPI --> AuthService
    RoomAPI --> RoomService
    BookingAPI --> BookingService
    PaymentAPI --> PaymentService
    ReviewAPI --> ReviewService
    
    AuthService --> UserRepo
    RoomService --> RoomRepo
    BookingService --> BookingRepo
    PaymentService --> PaymentRepo
    ReviewService --> ReviewRepo
    
    BookingService --> NotificationService
    PaymentService --> NotificationService
    
    UserRepo --> Database
    RoomRepo --> Database
    BookingRepo --> Database
    PaymentRepo --> Database
    ReviewRepo --> Database
    
    PaymentService --> PaymentGW
    NotificationService --> EmailSvc
    NotificationService --> SMSSvc
    
    style Presentation fill:#e3f2fd
    style API fill:#f3e5f5
    style Business fill:#e8f5e9
    style Data fill:#fff3e0
    style External fill:#fce4ec
```

---

## 6. SEQUENCE DIAGRAM (Booking Flow)

```mermaid
sequenceDiagram
    participant Customer as 👤 Customer
    participant Web as 🖥️ Web App
    participant BookingAPI as 📡 Booking API
    participant BookingService as 💼 Booking Service
    participant Database as 💾 Database
    participant PaymentGW as 💳 Payment Gateway
    participant Email as 📧 Email Service

    Customer->>Web: Select Room & Dates
    Web->>BookingAPI: POST /bookings/validate
    BookingAPI->>BookingService: validateAndCreateBooking()
    BookingService->>Database: Check room availability
    Database-->>BookingService: Available ✓
    
    BookingService->>Database: Create booking record
    Database-->>BookingService: Booking ID: BK001
    BookingService-->>BookingAPI: Booking created
    BookingAPI-->>Web: Return booking details
    Web->>Customer: Show payment form

    Customer->>Web: Enter payment details
    Web->>BookingAPI: POST /payments/process
    BookingAPI->>PaymentGW: Process payment
    PaymentGW-->>BookingAPI: Payment successful
    
    BookingAPI->>BookingService: confirmBooking(BK001)
    BookingService->>Database: Update booking status
    Database-->>BookingService: Status updated
    
    BookingService->>Email: sendConfirmationEmail()
    Email-->>Customer: Confirmation email
    Email-->>BookingService: Email sent ✓
    
    BookingService-->>BookingAPI: Booking confirmed
    BookingAPI-->>Web: Success response
    Web->>Customer: Show confirmation page
```

---

## Usage Instructions

1. **Copy any diagram code** above
2. **Paste into a Mermaid viewer**:
   - [Mermaid Live Editor](https://mermaid.live)
   - GitHub Markdown (just paste in .md files)
   - Obsidian
   - Notion
   - VS Code with Mermaid extension

3. **Customize as needed** - Change entities, relationships, or flows based on your specific requirements

---

## Key Features of These Diagrams

| Diagram | Purpose | Shows |
|---------|---------|-------|
| ER Diagram | Database structure | 9 entities, relationships, primary/foreign keys |
| Workflow | User journey | Complete booking process with decision points |
| Use Case | System interactions | Who does what, 14 use cases, 4 actor types |
| Data Flow | Information flow | How data moves through system layers |
| Sequence | Timing & order | Step-by-step interaction between components |
| Components | Architecture | Layered design with external integrations |

All diagrams are production-ready and can be used for technical documentation, presentations, or academic submissions.
