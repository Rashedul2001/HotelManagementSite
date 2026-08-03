# Hotel Management System - System Design Document (5 Pages)

## 1. System Overview & Architecture

### Key Characteristics:
- **Authentication**: Multi-provider OAuth (Google, Facebook, LinkedIn, GitHub) + local email/password
- **Architecture**: Three-tier ASP.NET Core with Entity Framework Core
- **Database**: SQL Server with dual DbContexts (Authentication + Business Domain)
- **Authorization**: Role-based access control (Admin, User)
- **API Pattern**: RESTful controllers with Razor Views (MVC)

### Three-Tier Architecture:
```
┌─────────────────────────────────────┐
│  PRESENTATION LAYER (Razor Views)   │
└────────────┬────────────────────────┘
             │ HTTP
┌────────────▼────────────────────────┐
│  BUSINESS LOGIC (Controllers,       │
│   Repositories, Services)            │
└────────────┬────────────────────────┘
             │ Entity Framework
┌────────────▼────────────────────────┐
│  DATA ACCESS (DbContext, ORM)       │
└────────────┬────────────────────────┘
             │ SQL
┌────────────▼────────────────────────┐
│  PERSISTENCE (SQL Server)           │
└─────────────────────────────────────┘
```

### Application Structure:
```
Controllers Layer:
├── AccountController    (Register, Login, OAuth, Email Verification)
├── UserController       (Profile, Dashboard, My Bookings)
├── AdminController      (Room Management, Bookings, Users, Reviews)
└── HomeController       (Browse, Search, Room Details)

Repository Layer:
├── IAuthAccountRepository    (User registration, OAuth linking)
└── IUserHotelRepository      (Room search, bookings, reviews)

Data Layer:
├── HotelAuthDbContext        (ASP.NET Identity users & roles)
└── HotelDbContext            (Business domain entities)
```

---

## 2. Database Design & Entity Relationships

### 8 Core Entities with Key Fields:

**User** (Customers)
- Id, IdentityId (FK to AspNetUser), Name, Email, NID, DateOfBirth
- Phone, Address, ProfileImage, ProfileImageType, About
- Relations: 1:N Accounts, 1:N Bookings, 1:N Reviews, 1:1 VerificationToken

**Account** (External Auth)
- Id, UserId (FK), ProviderType, ProviderId, AccessToken, RefreshToken
- AccessTokenExpires
- Relations: Many:1 User

**HotelRoom** (Inventory)
- Id, Name, Slug, Description, Price, Discount, RoomType
- NumberOfBeds, IsBooked, IsFeatured, CreatedAt
- Relations: 1:N Bookings, 1:N Reviews, 1:N Images, M:N Amenities

**Booking** (Reservations)
- Id, UserId (FK), HotelRoomId (FK), CheckInDate, CheckOutDate
- NumberOfDays, Adults, Children, SpecialRequests, Discount
- TotalPrice, Status (Pending/Confirmed/Cancelled), CreatedAt
- Relations: Many:1 User, Many:1 HotelRoom

**Review** (Ratings & Comments)
- Id, UserId (FK), HotelRoomId (FK), Rating (1-5), Comment, CreatedAt
- Relations: Many:1 User, Many:1 HotelRoom

**Amenity** (Features)
- Id, Name, Icon, Description
- Relations: M:N HotelRoom (via HotelRoomAmenities join table)

**ImageAndIcon** (Media)
- Id, HotelRoomId (FK), ImageBytes, ImageType, Category, UploadedAt
- Relations: Many:1 HotelRoom

**VerificationToken** (Email Confirmation)
- Id, UserId (FK), Token, ExpiryDate, IsUsed
- Relations: 1:1 User

### Entity Relationship Diagram:
```
┌──────────────┐
│ IdentityUser │
│(ASP.NET Core)│
└──────┬───────┘
       │ 1:1
       ▼
┌──────────────┐        ┌────────┐
│    User      │───1:N──▶│Account │
│ (Domain)     │        └────────┘
├──────────────┤
│ Id, Name     │        ┌────────┐
│ Email, Phone │───1:N──▶│Booking │─────┐
│ NID, Avatar  │        └────────┘     │
└───┬──────────┘                       │
    │                                   │
    │ 1:N            ┌──────────────┐   │
    └────────────────▶│  HotelRoom   │   │
                     ├──────────────┤   │
                     │ Id, Name     │   │
                     │ Price, Type  │──┬┘ M:1
                     │ IsBooked     │  │
                     └──┬──────┬────┘  │
                        │      │       │
                   M:N  │      │ 1:N   ▼ M:1
            ┌──────────┐ │      │    (join)
            │ Amenity  │ │      │
            └──────────┘ │      │
                        │      ▼
               ┌────────────────────┐
               │     Review         │
               │ (Rating, Comment)  │
               └────────────────────┘
```

---

## 3. API Endpoints & Request/Response Models

### AccountController - Authentication
```
POST   /Account/Register
       Input: {name, email, password, confirmPassword}
       Output: {success, message, userId, redirectUrl}

POST   /Account/LogIn
       Input: {email, password}
       Output: {success, redirectUrl}

GET    /Account/ExternalLogin?provider=google
       Redirects to OAuth provider

GET    /Account/ExternalLoginCallback
       Handles OAuth callback, creates/links Account

POST   /Account/LogOut
       Clears session

GET    /Account/VerifyEmail?token=xxxxx
       Marks VerificationToken as used
```

### UserController - Profile & Bookings
```
GET    /User/Profile
       Output: {userId, name, email, phone, address, profileImage}

POST   /User/UpdateProfile
       Input: {name, phone, address, profileImage}
       Output: {success, message}

GET    /User/Dashboard
       Output: {upcomingBookings[], pastBookings[], myReviews[]}

GET    /User/Bookings/{bookingId}
       Output: {bookingId, roomName, checkIn, checkOut, totalPrice, status}
```

### HomeController - Browse & Search
```
GET    /
       Output: {featuredRooms[], testimonials[], stats}

GET    /Rooms?page=1&pageSize=12
       Output: {rooms[], totalCount}

GET    /Rooms/{slug}
       Output: {
         id, name, description, price, discount,
         amenities[], images[], reviews[], availability
       }

POST   /Rooms/{roomId}/Book
       Input: {checkInDate, checkOutDate, adults, children, requests}
       Output: {bookingId, totalPrice, confirmationNumber}
```

### AdminController - Management
```
GET    /Admin/Dashboard
       Output: {totalBookings, revenue, avgRating, occupancyRate}

GET    /Admin/Rooms?page=1&pageSize=20
GET    /Admin/Bookings?status=confirmed
GET    /Admin/Users?role=user
GET    /Admin/Reviews?rating=3

POST   /Admin/Rooms/Create
       Input: {name, description, price, roomType, amenities[], images[]}
       Output: {roomId, success, message}

POST   /Admin/Rooms/{roomId}/Edit
DELETE /Admin/Rooms/{roomId}
```

---

## 4. Authentication & Authorization Flow

### Local Authentication Flow:
```
1. User enters email + password
2. POST /Account/LogIn → AccountController
3. Validate with UserManager.FindByEmailAsync()
4. Verify password hash with CheckPasswordAsync()
5. If valid: Create session/cookie
6. Redirect to /User/Dashboard
```

### OAuth Authentication Flow:
```
1. User clicks "Login with Google/Facebook/LinkedIn/GitHub"
2. GET /Account/ExternalLogin?provider=google
3. Redirect to provider's OAuth endpoint
4. User authenticates & grants permission
5. Provider redirects back to ExternalLoginCallback
6. System exchanges authorization code for user profile
7. Call IAuthAccountRepository.LinkExternalAccount()
8. If new user: Create User + Account
   If existing: Link Account to User
9. Create session → Redirect to /User/Dashboard
```

### Authorization Model:
```
Admin Role:
├── Create/Edit/Delete rooms
├── View all bookings
├── Manage users
├── Monitor reviews
└── View system statistics

User Role:
├── View own profile
├── Create/View/Cancel bookings
├── Submit reviews
└── Browse all rooms

Anonymous:
├── Browse rooms
├── View room details
├── Search/Filter
└── (Cannot book without login)
```

### Security Measures:
- **Password Storage**: ASP.NET Identity's PBKDF2 hashing
- **Communication**: HTTPS-only
- **Session**: Secure cookies with HttpOnly flag
- **CSRF Protection**: AntiForgeryToken on all POST forms
- **SQL Injection**: Entity Framework parameterized queries
- **XSS Protection**: Razor @Html.Encode() for user content
- **OAuth**: Secure token storage with RefreshToken support

---

## 5. Key Workflows & Data Flow Diagrams

### Booking Creation Workflow:
```
User Browses Rooms (HomeController.Index)
    ↓
User Searches/Filters (HomeController.Search)
    ↓ Repositories.GetRooms(filters, pagination)
    ↓ EF Core generates SQL → Execute → Map to DTOs
    ↓
User Clicks Room (HomeController.RoomDetail/{slug})
    ↓ Repositories.GetRoom(slug) + GetReviews + GetAmenities
    ↓
User Fills Booking Form (dates, guests, special requests)
    ↓
User Clicks "Book Now" (requires login, redirects if not)
    ↓
POST /Rooms/{roomId}/Book (AccountController.Book)
    ↓
Server Validates:
  - Check room availability (IsBooked = false)
  - Calculate nights: (CheckOut - CheckIn).Days
  - Calculate total: (Price - Discount) * Nights
  - Verify guest count > 0
    ↓
Create Booking entity
    ↓
Update HotelRoom.IsBooked = true
    ↓
Repositories.CreateBooking(booking)
    ↓ SaveChangesAsync()
    ↓
Return: {bookingId, confirmationNumber, totalPrice}
    ↓
Redirect to /User/Dashboard (show confirmation)
```

### Room Search & Filter Data Flow:
```
User Input: {checkIn, checkOut, roomType, minPrice, maxPrice, amenities}
    ↓
HomeController.Search(filters, page, pageSize)
    ↓
IUserHotelRepository.GetRooms(filters, pagination)
    ↓
HotelDbContext.HotelRooms
  .Where(r => r.RoomType == filters.Type)
  .Where(r => r.Price >= filters.MinPrice && r.Price <= filters.MaxPrice)
  .Where(r => !r.IsBooked)  // Check availability
  .Where(r => r.Amenities.Any(a => filters.AmenityIds.Contains(a.Id)))
  .Include(r => r.Amenities)
  .Include(r => r.Images)
  .Include(r => r.Reviews)
    ↓
Execute SQL Query
    ↓
Map to RoomDTO with pagination
    ↓
Return PagedResult<RoomDTO>
    ↓
Render View with filtered results + facets
```

### External Account Linking Flow:
```
User clicks "Login with Google"
    ↓
ExternalLogin(provider="google")
    ↓
Redirect to Google OAuth endpoint
    ↓
User authenticates & grants permission
    ↓
Google redirects to: /Account/ExternalLoginCallback?code=xxxxx
    ↓
Exchange code for access token + profile
    ↓
Extract: externalUserId, email, name, profilePicture
    ↓
Check if User exists: Repositories.FindByEmail(email)
    ↓
If exists:
  ├─ Link Account: Create Account entity
  ├─ Save Account (UserId = existingUser.Id, ProviderType="google")
  └─ Create session → Redirect /User/Dashboard
    ↓
If not exists:
  ├─ Create new User entity (email, name)
  ├─ Create Account entity (linked to new User)
  ├─ SaveChanges()
  └─ Create session → Redirect /User/Dashboard
```

---

## Summary

The Hotel Management System uses a **three-tier architecture** with clear separation between presentation (Razor Views), business logic (Controllers/Repositories), and data access (Entity Framework Core). 

**Key Strengths:**
- **Multi-authentication**: OAuth + local credentials
- **Role-based security**: Admin vs User permissions
- **Scalable design**: Repository pattern enables easy data layer swaps
- **Data integrity**: Cascade rules, foreign keys, entity validation
- **RESTful API**: Standard HTTP methods for CRUD operations

**Core Workflows:** User registration → Email verification → Room browsing → Booking creation → Review submission (all secured by role-based authorization)
