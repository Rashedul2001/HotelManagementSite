# Hotel Management System - System Design Document

## Table of Contents
1. [System Overview](#system-overview)
2. [Architecture Pattern](#architecture-pattern)
3. [System Architecture Diagram](#system-architecture-diagram)
4. [Database Design](#database-design)
5. [API Layer Design](#api-layer-design)
6. [Authentication & Authorization](#authentication--authorization)
7. [Component Interactions](#component-interactions)
8. [Data Flow Diagrams](#data-flow-diagrams)
9. [Infrastructure & Deployment](#infrastructure--deployment)
10. [Security Architecture](#security-architecture)
11. [Performance Considerations](#performance-considerations)
12. [Error Handling Strategy](#error-handling-strategy)

---

## System Overview

The Hotel Management System is a comprehensive web-based platform for managing hotel operations including room inventory, booking management, user authentication, and guest reviews. The system follows a three-tier architecture pattern with clear separation of concerns.

### Key Characteristics:
- **Multi-Provider Authentication**: Google, Facebook, LinkedIn, GitHub
- **Role-Based Access Control**: Admin and User roles
- **RESTful API**: Built on ASP.NET Core
- **Entity Framework Core**: ORM for data persistence
- **SQL Server**: Primary database
- **MVC Pattern**: Server-side rendering with Razor Views

### System Goals:
1. Provide seamless booking management
2. Enable multi-provider authentication
3. Support admin operations and system management
4. Maintain data integrity and security
5. Ensure scalability and performance

---

## Architecture Pattern

### Three-Tier Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                        │
│            (Razor Views, Client-Side Code)                   │
│  - User Interface                                            │
│  - Form Validation                                           │
│  - Client-Side Rendering                                    │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTP Requests/Responses
┌────────────────────▼────────────────────────────────────────┐
│                   BUSINESS LOGIC LAYER                       │
│          (Controllers, Services, Repositories)               │
│  - Request Handling (Controllers)                           │
│  - Business Rules (Services)                                │
│  - Data Access Abstraction (Repositories)                   │
│  - Authentication & Authorization                           │
└────────────────────┬────────────────────────────────────────┘
                     │ Entity Framework Core
┌────────────────────▼────────────────────────────────────────┐
│                    DATA ACCESS LAYER                         │
│         (Entity Framework Core, DbContext)                   │
│  - ORM Mapping                                              │
│  - Query Generation                                         │
│  - Transaction Management                                  │
└────────────────────┬────────────────────────────────────────┘
                     │ SQL Queries
┌────────────────────▼────────────────────────────────────────┐
│                   PERSISTENCE LAYER                          │
│                   (SQL Server)                               │
│  - User Authentication Data                                 │
│  - Hotel Business Data                                      │
│  - Transaction Logs                                         │
└─────────────────────────────────────────────────────────────┘
```

### Layered Components Breakdown

```
APPLICATION LAYER
├── Controllers
│   ├── AccountController      (Authentication, User Account)
│   ├── UserController         (User Profile Management)
│   ├── AdminController        (Admin Operations)
│   └── HomeController         (Public Pages)
├── Views (Razor)
│   ├── Account Views          (Login, Register)
│   ├── User Views             (Profile, Dashboard)
│   └── Admin Views            (Management Panels)
└── Models (ViewModels)
    ├── LoginModel
    ├── RegisterModel
    ├── EditUserModel
    └── PagedResult

SERVICE/BUSINESS LOGIC LAYER
├── Repositories (Data Access Abstraction)
│   ├── IAuthAccountRepository  (Auth Operations)
│   ├── IUserHotelRepository    (Hotel Business Operations)
│   ├── AuthAccountRepository   (Implementation)
│   └── UserHotelRepository     (Implementation)
├── Helpers
│   ├── CssClasses             (UI Constants)
│   ├── RoomTypes              (Room Type Definitions)
│   ├── ImageCategories        (Image Classifications)
│   └── HelperClass            (Utility Functions)
└── Services (Future: Business Logic Services)

DATA ACCESS LAYER
├── DbContexts
│   ├── HotelAuthDbContext     (Identity & Authentication)
│   └── HotelDbContext         (Business Domain)
├── Entity Models
│   ├── User                   (Business User)
│   ├── Account                (External Auth Account)
│   ├── Booking                (Room Bookings)
│   ├── HotelRoom              (Room Inventory)
│   ├── Review                 (Guest Reviews)
│   ├── Amenity                (Room Amenities)
│   ├── ImageAndIcon           (Media Storage)
│   └── VerificationToken      (Email Verification)
└── Configuration
    ├── Entity Relationships
    ├── Cascade Behaviors
    └── Constraints

EXTERNAL SERVICES
├── OAuth Providers
│   ├── Google OAuth 2.0
│   ├── Facebook OAuth
│   ├── LinkedIn OAuth
│   └── GitHub OAuth
└── Identity Framework
    ├── ASP.NET Identity
    ├── UserManager
    └── RoleManager
```

---

## System Architecture Diagram

### High-Level System Flow

```
                        ┌─────────────────────┐
                        │   External Users    │
                        └──────────┬──────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
            ┌───────▼──────┐  ┌───▼──────┐  ┌──▼─────────┐
            │  Web Browser │  │ Mobile   │  │  API Tools │
            └───────┬──────┘  └───┬──────┘  └──┬─────────┘
                    │              │              │
                    └──────────────┼──────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │   ASP.NET Core Web App      │
                    │   (HTTPS/Kestrel Server)    │
                    └──────────────┬──────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          │                        │                        │
    ┌─────▼──────┐         ┌───────▼────────┐      ┌───────▼────────┐
    │ Controllers│         │  Middleware    │      │  Authentication│
    │            │         │                │      │   Middleware   │
    │- Account   │         │- Logging       │      │                │
    │- User      │         │- Error Handling│      │- OAuth Pipeline│
    │- Admin     │         │- Security      │      │- JWT/Session   │
    │- Home      │         └────────────────┘      └────────────────┘
    └─────┬──────┘
          │
    ┌─────▼──────────────────────────────────────┐
    │         Service/Repository Layer            │
    │                                             │
    │  ┌──────────────────────────────────────┐  │
    │  │ IAuthAccountRepository               │  │
    │  │  - RegisterUser()                    │  │
    │  │  - LinkExternalAccount()             │  │
    │  │  - GetAuthenticatedUser()            │  │
    │  └──────────────────────────────────────┘  │
    │                                             │
    │  ┌──────────────────────────────────────┐  │
    │  │ IUserHotelRepository                 │  │
    │  │  - GetBookings()                     │  │
    │  │  - CreateBooking()                   │  │
    │  │  - GetRooms()                        │  │
    │  │  - GetReviews()                      │  │
    │  └──────────────────────────────────────┘  │
    └─────┬──────────────────────────────────────┘
          │
    ┌─────▼──────────────────────────────────────┐
    │        Entity Framework Core                │
    │                                             │
    │  ┌──────────────────────────────────────┐  │
    │  │  HotelAuthDbContext                  │  │
    │  │  - IdentityUser                      │  │
    │  │  - IdentityRole                      │  │
    │  │  - Relationships & Constraints       │  │
    │  └──────────────────────────────────────┘  │
    │                                             │
    │  ┌──────────────────────────────────────┐  │
    │  │  HotelDbContext                      │  │
    │  │  - Business Domain Entities          │  │
    │  │  - Relationships & Cascade Rules     │  │
    │  └──────────────────────────────────────┘  │
    └─────┬──────────────────────────────────────┘
          │
    ┌─────▼──────────────────────────────────────┐
    │          SQL Server Database                │
    │                                             │
    │  Authentication DB          Hotel DB        │
    │  ├─ Users                    ├─ Users       │
    │  ├─ Roles                    ├─ Accounts    │
    │  ├─ UserRoles               ├─ Bookings    │
    │  ├─ Claims                   ├─ HotelRooms  │
    │  └─ Logins                   ├─ Reviews     │
    │                              ├─ Amenities   │
    │                              ├─ Images      │
    │                              └─ Tokens      │
    └─────────────────────────────────────────────┘
          │
    ┌─────▼──────────────────────────────────────┐
    │       External OAuth Providers               │
    │                                             │
    │  ├─ Google Account                         │
    │  ├─ Facebook Account                       │
    │  ├─ LinkedIn Account                       │
    │  └─ GitHub Account                         │
    └─────────────────────────────────────────────┘
```

---

## Database Design

### Entity Relationship Diagram (ERD)

```
┌──────────────────────────────────┐
│         IdentityUser             │
│     (AspNetUsers Table)          │
├──────────────────────────────────┤
│ Id (PK)                          │
│ UserName                         │
│ Email                            │
│ PasswordHash                     │
│ SecurityStamp                    │
│ EmailConfirmed                   │
│ PhoneNumberConfirmed             │
│ TwoFactorEnabled                 │
│ LockoutEnd                       │
│ LockoutEnabled                   │
│ AccessFailedCount                │
└──────────────────────────────────┘
           │ 1:1
           │
           ▼
┌──────────────────────────────────┐
│          User (Domain)           │
│      (Users Table)               │
├──────────────────────────────────┤
│ Id (PK)                          │
│ IdentityId (FK→IdentityUser)    │
│ Name                             │
│ Email                            │
│ NID                              │
│ DateOfBirth                      │
│ PhoneNumber                      │
│ Address                          │
│ ProfileImage (bytes)             │
│ ProfileImageType                 │
│ About                            │
│ VerificationTokenId (FK)         │
└──────────────────────────────────┘
      │ 1:N        │ 1:N        │ 1:N
      │            │            │
      ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│ Account  │ │ Booking  │ │ Review   │
└──────────┘ └──────────┘ └──────────┘
      │            │            │
      │            │            │
      │      ┌─────▼─────┐     │
      │      │ HotelRoom │◄────┘
      │      ├───────────┤
      │      │ Id (PK)   │
      │      │ Name      │
      │      │ Slug      │
      │      │ Desc      │
      │      │ Price     │
      │      │ Discount  │
      │      │ RoomType  │
      │      │ IsBooked  │
      │      │ IsFeatured│
      │      └─────┬─────┘
      │            │ M:N
      │            │
      │      ┌─────▼──────────┐
      │      │ Amenity        │
      │      │ (Many-to-Many) │
      │      └────────────────┘
      │
      └─────────┐
                │ 1:N
                ▼
        ┌──────────────┐
        │ ImageAndIcon │
        ├──────────────┤
        │ Id (PK)      │
        │ ImageBytes   │
        │ ImageType    │
        │ Category     │
        │ HotelRoomId  │
        └──────────────┘
```

### Core Entities Description

#### 1. **User (Domain Model)**
```
Purpose: Represents a customer/user in the system
Relationships:
  - 1:Many → Accounts (External auth links)
  - 1:Many → Bookings (Room reservations)
  - 1:Many → Reviews (Guest feedback)
  - 1:1 → VerificationToken (Email verification)

Key Fields:
  - IdentityId: Links to ASP.NET Identity
  - Name, Email: Core user information
  - NID: National ID for KYC
  - ProfileImage: Stored as byte array
  - VerificationToken: For email confirmation
```

#### 2. **Account (External Authentication)**
```
Purpose: Tracks external OAuth provider connections
Relationships:
  - Many:1 → User

Key Fields:
  - ProviderType: google, facebook, linkedin, github
  - ProviderId: Provider-specific user identifier
  - AccessToken/RefreshToken: OAuth credentials
  - AccessTokenExpires: Token expiration timestamp
```

#### 3. **HotelRoom (Inventory)**
```
Purpose: Manages room inventory and availability
Relationships:
  - 1:Many → Bookings (Room reservations)
  - 1:Many → Reviews (Guest ratings)
  - 1:Many → ImageAndIcon (Room photos)
  - Many:Many ↔ Amenity (Room features)

Key Fields:
  - Slug: URL-friendly identifier
  - Price: Nightly rate
  - RoomType: Category (Basic, Standard, Deluxe, etc.)
  - IsBooked: Current availability status
  - Amenities: M:M relationship table
```

#### 4. **Booking (Reservations)**
```
Purpose: Tracks room reservations and payments
Relationships:
  - Many:1 → User
  - Many:1 → HotelRoom

Key Fields:
  - CheckInDate, CheckOutDate: Stay dates
  - NumberOfDays: Calculated duration
  - Adults, Children: Guest count
  - Discount: Promotional discount
  - TotalPrice: Final payment amount
```

#### 5. **Review (Guest Feedback)**
```
Purpose: Stores guest ratings and comments
Relationships:
  - Many:1 → User
  - Many:1 → HotelRoom

Key Fields:
  - Rating: Guest satisfaction score
  - Comment: Review text
  - CreatedAt: Timestamp
```

#### 6. **Amenity (Room Features)**
```
Purpose: Defines available room features
Relationships:
  - Many:Many ↔ HotelRoom (via HotelRoomAmenities join table)

Key Fields:
  - Name: Amenity name (WiFi, TV, etc.)
  - Icon: Visual representation
  - Description: Feature details
```

#### 7. **ImageAndIcon (Media Storage)**
```
Purpose: Stores room images and media
Relationships:
  - Many:1 → HotelRoom

Key Fields:
  - ImageBytes: Binary image data
  - ImageType: MIME type
  - Category: Image classification
  - HotelRoomId: Associated room
```

#### 8. **VerificationToken (Email Confirmation)**
```
Purpose: Manages email verification tokens
Relationships:
  - 1:1 → User

Key Fields:
  - Token: Unique verification code
  - ExpiryDate: Token expiration
  - IsUsed: Redemption status
```

---

## API Layer Design

### Controller Structure

#### 1. **AccountController**
Handles authentication and account management.

```
Endpoints:
├── GET /Account/Register
│   - Display registration form
│   
├── POST /Account/Register
│   - Create new user account
│   - Validate input
│   - Hash password
│   - Create User domain object
│   
├── GET /Account/LogIn
│   - Display login form
│   
├── POST /Account/LogIn
│   - Authenticate user credentials
│   - Establish session
│   
├── GET /Account/ExternalLogin
│   - Redirect to OAuth provider
│   
├── GET /Account/ExternalLoginCallback
│   - Handle OAuth provider redirect
│   - Link external account to User
│   - Create session
│   
├── POST /Account/LogOut
│   - Clear authentication
│   - Destroy session
│   
└── GET /Account/VerifyEmail
    - Confirm email address
    - Mark VerificationToken as used
```

#### 2. **UserController**
Manages user profile and personal data.

```
Endpoints:
├── GET /User/Profile
│   - Display user profile
│   - Require authentication
│   
├── POST /User/UpdateProfile
│   - Update user information
│   - Validate input
│   - Update profile image if provided
│   
├── GET /User/Dashboard
│   - Show user bookings
│   - Display past reviews
│   - Personal booking history
│   
└── GET /User/Bookings/{id}
    - Show specific booking details
    - Display associated room info
```

#### 3. **AdminController**
Administrative operations and management.

```
Endpoints:
├── GET /Admin/Dashboard
│   - System statistics
│   - Revenue metrics
│   - Booking overview
│   
├── GET /Admin/Rooms
│   - List all rooms with pagination
│   - Filter by status
│   
├── POST /Admin/Rooms/Create
│   - Add new room to inventory
│   - Set price, amenities
│   - Upload room images
│   
├── POST /Admin/Rooms/{id}/Edit
│   - Modify room details
│   - Update pricing
│   - Manage amenities
│   
├── DELETE /Admin/Rooms/{id}
│   - Remove room from inventory
│   
├── GET /Admin/Bookings
│   - View all bookings
│   - Filter and sort
│   
├── GET /Admin/Users
│   - Manage user accounts
│   - View user information
│   - Deactivate accounts
│   
├── GET /Admin/Reviews
│   - Monitor guest reviews
│   - Flag inappropriate content
│   
└── POST /Admin/Settings
    - Configure system settings
    - Manage prices
    - System preferences
```

#### 4. **HomeController**
Public-facing pages and browsing.

```
Endpoints:
├── GET /
│   - Homepage with featured rooms
│   
├── GET /Search
│   - Room search by criteria
│   - Filter by price, type, amenities
│   
├── GET /Rooms
│   - Browse all available rooms
│   - Pagination
│   
├── GET /Rooms/{slug}
│   - Room details page
│   - Amenities, reviews
│   - Booking form
│   
└── POST /Rooms/{id}/Book
    - Create booking
    - Calculate total price
    - Process reservation
```

### Request-Response Models

```
Register Request:
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "SecurePassword123!",
  "confirmPassword": "SecurePassword123!"
}

Response:
{
  "success": true,
  "message": "Registration successful",
  "userId": 1,
  "redirectUrl": "/Account/VerifyEmail"
}

─────────────────────────

Booking Request:
{
  "roomId": 5,
  "checkInDate": "2024-12-15",
  "checkOutDate": "2024-12-20",
  "adults": 2,
  "children": 1,
  "specialRequests": "Late checkout preferred"
}

Response:
{
  "success": true,
  "bookingId": 42,
  "totalPrice": 2500,
  "confirmationNumber": "HOTEL-2024-12345",
  "bookingDate": "2024-11-01T10:30:00Z"
}

─────────────────────────

Room Details Response:
{
  "id": 5,
  "name": "Deluxe Ocean View",
  "slug": "deluxe-ocean-view",
  "price": 500,
  "discount": 10,
  "roomType": "Deluxe",
  "description": "Beautiful room with ocean view...",
  "numberOfBeds": 2,
  "images": [
    { "id": 1, "url": "/images/room-1.jpg" }
  ],
  "amenities": [
    { "id": 1, "name": "WiFi" },
    { "id": 2, "name": "Air Conditioning" }
  ],
  "reviews": [
    {
      "userId": 1,
      "userName": "Jane",
      "rating": 5,
      "comment": "Excellent stay!",
      "createdAt": "2024-10-15T14:20:00Z"
    }
  ],
  "availability": true
}
```

---

## Authentication & Authorization

### Authentication Flow

```
┌─────────────────────────────────────────────────────────────┐
│              AUTHENTICATION FLOW DIAGRAM                     │
└─────────────────────────────────────────────────────────────┘

1. LOCAL AUTHENTICATION
   
   User Input                ASP.NET Identity
   │                         │
   ├─ Email ─────────────────▶│
   ├─ Password ───────────────▶│
   │                         │
   │                    Password Hash Verification
   │                         │
   │                    Check UserManager
   │                         │
   │                    ✓ Valid Credentials
   │                         │
   │◀─────── IdentityUser ────│
   │
   └──▶ Create Principal
       Add Claims
       Set Cookie
       Redirect


2. EXTERNAL (OAUTH) AUTHENTICATION

   User Input                 OAuth Provider
   │                         │
   ├─ Click "Login with Google"
   │                         │
   └──▶ Redirect to Provider ──────────────────────▶│
       (Challenge)           │
                            │
                    User Grants Permission
                            │
       ◀──────── Auth Code ──│
       (Callback)
       │
   ├─ POST /signin-google
   ├─ Exchange Code for Token
   ├─ Fetch User Profile
   │
   └──▶ Link to Existing User OR Create New
       Create Principal
       Set Cookie
       Redirect to Dashboard
```

### Authorization Levels

```
ROLE HIERARCHY
│
├─ Anonymous
│  ├─ View Public Pages
│  ├─ View Room Listings
│  └─ View Room Details
│
├─ Authenticated User
│  ├─ Previous + Anonymous permissions
│  ├─ Create Bookings
│  ├─ Manage Own Profile
│  ├─ View Own Booking History
│  ├─ Submit Reviews
│  └─ Manage Own Account
│
└─ Administrator
   ├─ All User permissions
   ├─ View All Bookings
   ├─ View All Users
   ├─ Create/Edit/Delete Rooms
   ├─ Manage Room Pricing
   ├─ Manage Amenities
   ├─ View System Reports
   ├─ Moderate Reviews
   └─ System Configuration
```

### Security Measures

```
1. PASSWORD SECURITY
   ├─ Bcrypt Hashing (ASP.NET Identity default)
   ├─ Salted Hash Storage
   ├─ Password Requirements:
   │  ├─ Minimum 6 characters (configurable)
   │  ├─ Case sensitivity
   │  └─ Special characters recommended
   │
2. SESSION MANAGEMENT
   ├─ HTTPOnly Cookies
   ├─ SameSite=Strict
   ├─ Secure Flag (HTTPS only)
   ├─ 30-minute idle timeout
   └─ Automatic cleanup
   │
3. CSRF PROTECTION
   ├─ Antiforgery Tokens on Forms
   ├─ Token Validation on POST
   ├─ Token Rotation per Request
   │
4. XSS PREVENTION
   ├─ HTML Encoding Output
   ├─ Content Security Policy Headers
   ├─ Input Sanitization
   │
5. SQL INJECTION PREVENTION
   ├─ Parameterized Queries (EF Core)
   ├─ No String Concatenation in Queries
   ├─ Prepared Statements
```

---

## Component Interactions

### Booking Workflow

```
User Request Flow: Room Booking

1. User Views Room Details
   HomeController.RoomDetails(slug)
   │
   ├─ UserHotelRepository.GetRoomBySlug(slug)
   ├─ UserHotelRepository.GetRoomReviews(roomId)
   ├─ UserHotelRepository.GetRoomAmenities(roomId)
   │
   └─ Return: RoomDetailViewModel
      Display: Views/Home/RoomDetail.cshtml

2. User Submits Booking Form
   HomeController.CreateBooking(bookingModel)
   │
   ├─ Validate Model State
   ├─ Validate Dates
   ├─ Check Room Availability
   │
   ├─ Create Booking Entity
   │  {
   │    UserId: CurrentUserId,
   │    HotelRoomId: roomId,
   │    CheckInDate: model.CheckIn,
   │    CheckOutDate: model.CheckOut,
   │    Adults: model.Adults,
   │    Children: model.Children,
   │    NumberOfDays: CalculateDays(),
   │    Discount: ApplyPromoCode(),
   │    TotalPrice: CalculateTotal()
   │  }
   │
   ├─ UserHotelRepository.CreateBooking(booking)
   │
   ├─ DbContext.Bookings.Add(booking)
   ├─ DbContext.SaveChanges()
   │
   ├─ Update Room Status
   │  userHotelRepository.UpdateRoomAvailability(roomId)
   │
   └─ Send Confirmation Email
      Return: Redirect to confirmation page


3. Booking Confirmation
   HomeController.BookingConfirmation(bookingId)
   │
   ├─ UserHotelRepository.GetBooking(bookingId)
   ├─ UserHotelRepository.GetBookingRoom(roomId)
   │
   └─ Return: BookingConfirmationViewModel
      Display: Confirmation Details + Invoice


4. Admin Reviews Booking
   AdminController.ViewBookings()
   │
   ├─ Authenticate User (Admin Role)
   ├─ UserHotelRepository.GetAllBookings(pageNumber)
   │
   └─ Return: PagedResult<BookingViewModel>
      Display: Bookings Table with Filters
```

### User Registration Workflow

```
1. User Submits Registration Form
   AccountController.Register(registerModel)
   │
   ├─ Validate Input
   ├─ Check Email Uniqueness
   │
   ├─ Create IdentityUser (ASP.NET Identity)
   │  userManager.CreateAsync(identityUser, password)
   │
   ├─ Create Domain User
   │  {
   │    Name: registerModel.Name,
   │    Email: registerModel.Email,
   │    IdentityId: identityUser.Id,
   │    VerificationTokenId: null
   │  }
   │
   ├─ AuthAccountRepository.RegisterUser(domainUser)
   │
   ├─ DbContext.Users.Add(domainUser)
   ├─ DbContext.SaveChanges()
   │
   ├─ Generate Verification Token
   │  tokenProvider.GenerateAsync(userManager, identityUser, "EmailConfirmation")
   │
   ├─ Create VerificationToken Entity
   │  {
   │    UserId: domainUser.Id,
   │    Token: generatedToken,
   │    ExpiryDate: DateTime.UtcNow.AddDays(7),
   │    IsUsed: false
   │  }
   │
   ├─ DbContext.VerificationTokens.Add(token)
   ├─ DbContext.SaveChanges()
   │
   ├─ Send Verification Email
   │  Email includes: verification link
   │
   └─ Redirect: Email Verification Required Page


2. User Clicks Email Verification Link
   AccountController.VerifyEmail(userId, token)
   │
   ├─ Retrieve VerificationToken
   ├─ Validate Token (not used, not expired)
   ├─ Mark VerificationToken.IsUsed = true
   ├─ ConfirmEmailAsync(identityUser)
   │
   └─ Redirect: Login Page


3. User Logs In
   AccountController.Login(loginModel)
   │
   ├─ Find User by Email
   ├─ Verify Password Hash
   ├─ Create ClaimsPrincipal
   ├─ SignInAsync()
   │
   └─ Redirect: Dashboard
```

### External Auth Linking Workflow

```
1. User Clicks "Login with Google"
   AccountController.ExternalLogin("google")
   │
   ├─ Create AuthenticationProperties
   ├─ Set ReturnUrl
   │
   └─ Challenge (Redirect to Google OAuth)
      https://accounts.google.com/o/oauth2/v2/auth?...


2. User Grants Permission
   Google redirects to: /signin-google callback


3. Process OAuth Callback
   AccountController.ExternalLoginCallback()
   │
   ├─ Retrieve External Login Info
   ├─ Get External Principal (Google claims)
   │
   ├─ Get or Create User
   │  a) If User exists with this email
   │     └─ Link Account to existing user
   │  b) If User doesn't exist
   │     └─ Create new User
   │
   ├─ Create Account Entity
   │  {
   │    ProviderType: "google",
   │    ProviderId: externalLogin.LoginProvider,
   │    ProviderAccountId: externalLogin.ProviderKey,
   │    AccessToken: externalPrincipal.GetAccessToken(),
   │    RefreshToken: externalPrincipal.GetRefreshToken(),
   │    AccessTokenExpires: tokenExpiry
   │  }
   │
   ├─ AuthAccountRepository.LinkExternalAccount(account)
   │
   ├─ DbContext.Accounts.Add(account)
   ├─ DbContext.SaveChanges()
   │
   ├─ Sign In User
   └─ Redirect: Dashboard
```

---

## Data Flow Diagrams

### Room Search & Filter Flow

```
User Input
├─ Check-In Date
├─ Check-Out Date
├─ Number of Guests
├─ Room Type (filter)
├─ Price Range (filter)
└─ Amenities (filter)
│
▼
HomeController.SearchRooms(searchCriteria)
│
├─ Validate Input
├─ Parse Filters
│
▼
UserHotelRepository.SearchRooms(criteria)
│
├─ Query HotelRooms DbSet
├─ Apply Filters:
│  ├─ Where RoomType == selectedType
│  ├─ Where Price.IsBetween(minPrice, maxPrice)
│  ├─ Where Amenities.Any(a => selectedAmenities.Contains(a.Id))
│  │
│  └─ Check Availability:
│     ├─ Not Booked during date range
│     ├─ Query Bookings
│     └─ Exclude booked dates
│
├─ Sort Results (by price, rating, etc.)
├─ Apply Pagination (20 rooms per page)
│
▼
Entity Framework Core
│
├─ Generate SQL Query
│  SELECT r.* FROM HotelRooms r
│  JOIN Bookings b ON r.Id = b.HotelRoomId
│  WHERE r.RoomType = @RoomType
│  AND r.Price BETWEEN @MinPrice AND @MaxPrice
│  AND NOT EXISTS (
│    SELECT 1 FROM Bookings
│    WHERE HotelRoomId = r.Id
│    AND CheckInDate < @CheckOut
│    AND CheckOutDate > @CheckIn
│  )
│
▼
SQL Server Database
│
├─ Execute Query
├─ Return Results
│
▼
Entity Framework Core (Mapping)
│
├─ Map Rows to HotelRoom Objects
├─ Lazy Load Relations (if needed)
│  ├─ Images
│  ├─ Amenities
│  └─ Reviews
│
▼
UserHotelRepository (Formatting)
│
├─ Convert to ViewModels
├─ Calculate Average Rating
├─ Prepare Response Model
│
▼
Controller
│
├─ Return View
│
▼
Razor View Engine
│
├─ Render Results HTML
│
▼
HTTP Response
│
└─ Send to Client Browser
```

### Review Submission Flow

```
User Submits Review Form
├─ BookingId
├─ Rating (1-5 stars)
├─ Comment Text
│
▼
HomeController.SubmitReview(reviewModel)
│
├─ Authenticate User
├─ Verify User owns Booking
├─ Validate Input
│
▼
Create Review Entity
{
  UserId: currentUser.Id,
  HotelRoomId: booking.HotelRoomId,
  Rating: reviewModel.Rating,
  Comment: reviewModel.Comment,
  CreatedAt: DateTime.UtcNow,
  IsApproved: false (for moderation)
}
│
▼
UserHotelRepository.SubmitReview(review)
│
├─ DbContext.Reviews.Add(review)
├─ DbContext.SaveChanges()
│
▼
Update Room Average Rating
│
├─ Calculate new average
│  SELECT AVG(Rating) FROM Reviews
│  WHERE HotelRoomId = @RoomId
│
├─ Update HotelRoom.AverageRating
│
▼
Admin Notification
│
├─ Queue Background Job
├─ Notify Admin of New Review
├─ Flag if rating is very low (<2 stars)
│
▼
User Confirmation
│
└─ Display: "Review submitted successfully"
```

---

## Infrastructure & Deployment

### Development Environment

```
├─ Local Machine
│  ├─ .NET 8+ Runtime
│  ├─ SQL Server LocalDB or Express
│  ├─ Visual Studio 2022 / VS Code
│  └─ Git
│
├─ Dependencies (NuGet Packages)
│  ├─ Microsoft.AspNetCore.Identity.EntityFrameworkCore
│  ├─ Microsoft.EntityFrameworkCore.SqlServer
│  ├─ Microsoft.AspNetCore.Authentication.Google
│  ├─ Microsoft.AspNetCore.Authentication.Facebook
│  ├─ Microsoft.AspNetCore.Authentication.OAuth
│  └─ [Other middleware packages]
│
├─ Configuration Files
│  ├─ appsettings.json
│  │  ├─ Connection Strings
│  │  ├─ Authentication Options
│  │  ├─ Logging Configuration
│  │  └─ Custom Settings
│  │
│  └─ appsettings.Development.json
│     └─ Development-specific overrides
│
└─ Tools
   ├─ Entity Framework Core CLI
   ├─ SQL Server Management Studio
   └─ Git/GitHub Desktop
```

### Production Environment (Recommended)

```
┌─────────────────────────────────────────────┐
│        Production Deployment Stack           │
└─────────────────────────────────────────────┘

Load Balancer / WAF
├─ DDoS Protection
├─ SSL/TLS Termination
├─ Request Filtering
│
▼
┌─────────────────────────────────────────────┐
│        Web Server (Azure App Service        │
│          or IIS on Windows Server)          │
├─────────────────────────────────────────────┤
│ • ASP.NET Core Kestrel                      │
│ • Multiple Instances (Horizontal Scaling)   │
│ • Health Checks                              │
│ • Auto-scaling based on load                │
└──────────────┬──────────────────────────────┘
               │
          ┌────▼─────┐
          │  Cache   │
          │  (Redis) │
          └────┬─────┘
               │
   ┌───────────┼───────────┐
   │           │           │
   ▼           ▼           ▼
┌──────┐  ┌──────┐   ┌──────────┐
│ SQL  │  │ Blob │   │ CDN      │
│Server│  │Store │   │(Images)  │
└──────┘  └──────┘   └──────────┘

Monitoring:
├─ Application Insights
├─ Log Analytics
├─ Performance Monitoring
├─ Error Tracking
└─ Alerts & Notifications

Backup:
├─ Database Daily Backups
├─ Geo-redundant Storage
├─ Point-in-time Recovery
└─ Disaster Recovery Plan
```

### Database Migrations Strategy

```
Development
    ├─ Run locally
    ├─ Test with real data
    └─ Rollback capability
           │
           ▼
Staging
    ├─ Test against prod-like data
    ├─ Performance validation
    └─ Approval process
           │
           ▼
Production
    ├─ Backup database first
    ├─ Execute migration
    ├─ Monitor performance
    └─ Rollback plan ready
           │
           ▼
EF Core Migrations
    dotnet ef migrations add MigrationName
    dotnet ef database update
```

---

## Security Architecture

### Multi-Layer Security Model

```
Layer 1: Network Security
├─ HTTPS/TLS 1.3
├─ WAF Rules
├─ DDoS Protection
├─ IP Whitelisting (Admin endpoints)
│
Layer 2: Application Security
├─ Input Validation
├─ Output Encoding
├─ CSRF Tokens
├─ XSS Prevention
├─ SQL Injection Prevention
│
Layer 3: Authentication & Authorization
├─ Secure Password Hashing (Bcrypt)
├─ Multi-factor Auth (Future)
├─ Role-Based Access Control
├─ Session Management
│
Layer 4: Data Security
├─ Encryption at Rest
├─ Encryption in Transit
├─ Sensitive Data Masking
├─ Access Logs & Audit Trail
│
Layer 5: Infrastructure Security
├─ Firewall Rules
├─ Network Segmentation
├─ Intrusion Detection
├─ Vulnerability Scanning
```

### Data Protection Implementation

```
Sensitive Data Fields:
├─ Password Hash
│  └─ Protected by: Bcrypt algorithm
│
├─ Credit Card (if stored - NOT RECOMMENDED)
│  └─ Protected by: Encryption, PCI-DSS compliance
│
├─ Booking Details
│  └─ Protected by: User ownership check, audit logs
│
├─ User Email
│  └─ Protected by: GDPR compliance, encryption in transit
│
└─ Profile Information
   └─ Protected by: RBAC, encryption at rest
```

---

## Performance Considerations

### Database Query Optimization

```
1. INDEXING STRATEGY
   ├─ Primary Indexes
   │  └─ Id on all tables
   │
   ├─ Foreign Key Indexes
   │  ├─ UserId (Bookings, Reviews)
   │  ├─ HotelRoomId (Bookings, Reviews, Images)
   │  └─ ProviderId (Accounts)
   │
   ├─ Search Indexes
   │  ├─ Email (Users - unique)
   │  ├─ Slug (HotelRooms - unique)
   │  ├─ RoomType (HotelRooms)
   │  └─ CheckInDate/CheckOutDate (Bookings)
   │
   └─ Composite Indexes
      └─ (HotelRoomId, CheckInDate, CheckOutDate) on Bookings
         for availability queries

2. QUERY PATTERNS
   ├─ Room Search Query
   │  Time: ~100ms
   │  Result: 20 rooms with relations loaded
   │
   ├─ User Booking History
   │  Time: ~50ms
   │  Result: 10-20 bookings with room details
   │
   ├─ Room Details with Reviews
   │  Time: ~80ms
   │  Result: Room + 50 reviews
   │
   └─ Availability Check
      Time: ~30ms
      Result: Date range availability

3. CACHING STRATEGY
   ├─ Room Catalog (Redis)
   │  TTL: 1 hour
   │  Key: room:all:{page}
   │  Size: ~1MB per page
   │
   ├─ Room Details (Redis)
   │  TTL: 2 hours
   │  Key: room:{roomId}
   │  Size: ~50KB
   │
   ├─ Amenities List (Redis)
   │  TTL: 24 hours
   │  Key: amenities:list
   │  Size: ~5KB
   │
   └─ User Session (Cache)
      TTL: 30 minutes
      Key: session:{userId}
      Size: ~1KB
```

### Pagination Implementation

```
Request: /Rooms?page=2&pageSize=20

Default: 20 items per page

DbContext.HotelRooms
  .AsNoTracking()
  .Skip((pageNumber - 1) * pageSize)
  .Take(pageSize)
  .ToListAsync()

Return Model:
{
  data: [rooms...],
  currentPage: 2,
  totalPages: 15,
  totalItems: 287,
  pageSize: 20,
  hasNextPage: true,
  hasPreviousPage: true
}
```

---

## Error Handling Strategy

### Exception Handling Layers

```
┌─────────────────────────────────────────────┐
│        Global Exception Middleware           │
│   (Catches unhandled exceptions)            │
└──────────────────┬──────────────────────────┘
                   │
        ┌──────────▼──────────┐
        │ Exception Type      │
        └──────────┬──────────┘
                   │
        ┌──────────┴──────────────────────┐
        │                                 │
   ┌────▼────┐                      ┌────▼─────┐
   │Database  │                     │Validation│
   │Exceptions│                     │Exceptions│
   ├──────────┤                     ├──────────┤
   │ Return   │                     │ Return   │
   │500 Error │                     │400 Error │
   │Log Full  │                     │Log Info  │
   │Details   │                     │          │
   └──────────┘                     └──────────┘

        ┌────────┬───────────────────┬────────┐
        │        │                   │        │
   ┌────▼─┐ ┌───▼────┐        ┌─────▼──┐ ┌─▼────────┐
   │404   │ │401 Unauth│      │403 Forbidden│Timeout  │
   │Not   │ │           │      │Insufficient  │Errors  │
   │Found │ │ Redirect  │      │Permissions   │Retry   │
   │      │ │ to Login  │      │             │          │
   └──────┘ └───────────┘      └──────────────┴─────────┘

Response Format:
{
  "error": {
    "code": "BOOKING_CONFLICT",
    "message": "Room unavailable for selected dates",
    "statusCode": 409,
    "timestamp": "2024-11-01T10:30:00Z",
    "traceId": "0HN1GOFR2KA1H:00000001"
  }
}
```

### Business Logic Error Handling

```
Booking Creation Error Scenarios:

1. Room Not Available
   - Check: Booking exists for dates
   - Action: Return 409 Conflict
   - Message: "Room unavailable 15-20 Dec"

2. Invalid Date Range
   - Check: CheckOut > CheckIn
   - Action: Return 400 Bad Request
   - Message: "Checkout date must be after check-in"

3. User Not Authenticated
   - Check: [Authorize] attribute
   - Action: Redirect to login
   - Return: 401 Unauthorized

4. Insufficient Permissions
   - Check: User is Admin for delete
   - Action: Return 403 Forbidden
   - Message: "Only admins can delete bookings"

5. Database Constraint Violation
   - Check: Foreign key reference
   - Action: Return 400 Bad Request
   - Message: "Invalid room or user ID"

6. Concurrency Conflict
   - Check: Optimistic locking
   - Action: Return 409 Conflict
   - Message: "Booking was modified, please refresh"
```

---

## Summary of Key Components

| Component | Purpose | Technology |
|-----------|---------|-----------|
| **Controllers** | Request routing & responses | ASP.NET Core MVC |
| **Repositories** | Data access abstraction | Entity Framework Core |
| **DbContext** | ORM mapping & relations | EF Core, SQL Server |
| **Models** | Domain objects & ViewModels | C# Classes |
| **Views** | User interface rendering | Razor Templates |
| **Middleware** | Cross-cutting concerns | ASP.NET Core Pipeline |
| **Identity** | Authentication & authorization | ASP.NET Identity |
| **OAuth** | External authentication | OAuth 2.0 Providers |

---

## Future Scalability Considerations

```
1. Microservices Architecture
   ├─ Authentication Service
   ├─ Booking Service
   ├─ Payment Service
   ├─ Notification Service
   └─ Reporting Service

2. Message Queue Integration
   ├─ Background Jobs (email, reports)
   ├─ Event-driven communication
   └─ Async processing

3. API Gateway
   ├─ Single entry point
   ├─ Request throttling
   ├─ Route management
   └─ Version management

4. Real-time Features
   ├─ WebSocket for live notifications
   ├─ SignalR for real-time updates
   └─ Live availability checking

5. Analytics & Reporting
   ├─ Separate reporting DB
   ├─ Data warehouse
   └─ BI tools integration

6. Machine Learning
   ├─ Price prediction
   ├─ Occupancy forecasting
   ├─ Recommendation engine
   └─ Churn prediction
```

---

## Conclusion

This system design provides a solid foundation for a scalable, secure, and maintainable hotel management system. The three-tier architecture separates concerns effectively, the authentication system is robust with multi-provider support, and the database design is normalized and efficient. The implementation follows ASP.NET Core best practices and is ready for both current requirements and future enhancements.

Key strengths:
- Clear separation of concerns
- Flexible authentication system
- Proper data modeling with relationships
- Built-in security measures
- Performance optimization strategies
- Comprehensive error handling

The system is production-ready and can be extended with additional features such as payment integration, real-time notifications, and advanced reporting capabilities.
