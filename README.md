# Store Rating & Review Platform

A full-stack web application that allows users to register, log in, and submit ratings for stores registered on the platform.  
The system supports **role-based access control** with three types of users: **System Administrator, Normal User, and Store Owner**.  

---

##  Tech Stack
- **Frontend:** React.js  
- **Backend:** Express.js / Loopback / NestJS (choose one)  
- **Database:** PostgreSQL / MySQL  

---

##  User Roles & Functionalities

###  System Administrator
- Add new stores, normal users, and admin users.  
- Dashboard displaying:  
  - Total number of users  
  - Total number of stores  
  - Total number of submitted ratings  
- Manage users (Add, View, Filter by Name/Email/Address/Role).  
- View list of stores with Name, Email, Address, and Average Rating.  
- View detailed user profiles (Name, Email, Address, Role).  
- If the user is a **Store Owner**, their store's rating is also displayed.  
- Logout functionality.  

---

###  Normal User
- Register via signup form.  
- Login & logout.  
- Update password after login.  
- View all registered stores.  
- Search stores by **Name** or **Address**.  
- Store listing includes:  
  - Store Name  
  - Address  
  - Overall Rating  
  - User’s Submitted Rating  
- Submit or update a rating (1–5) for a store.  

---

###  Store Owner
- Login & logout.  
- Update password after login.  
- Dashboard:  
  - View users who rated their store.  
  - See the **average rating** of their store.  

---

##  Form Validations
- **Name:** Min 20 characters, Max 60 characters.  
- **Address:** Max 400 characters.  
- **Password:** 8–16 characters, must include at least one uppercase letter and one special character.  
- **Email:** Must follow standard email validation rules.  

---

##  Features
- Role-based access control (Admin, User, Store Owner).  
- Sorting and filtering in all listings (Name, Email, Address, Role).  
- Secure authentication system with JWT.  
- Password encryption using bcrypt.  
- Responsive UI with validations.  

---

##  Database Schema (Suggested)

### `users` table
| Field     | Type         | Constraints                          |
|-----------|-------------|---------------------------------------|
| id        | INT (PK)    | Auto Increment                        |
| name      | VARCHAR(60) | NOT NULL                              |
| email     | VARCHAR(100)| UNIQUE, NOT NULL                      |
| password  | VARCHAR(255)| NOT NULL (hashed)                     |
| address   | VARCHAR(400)| NOT NULL                              |
| role      | ENUM        | ('ADMIN', 'USER', 'OWNER')            |

### `stores` table
| Field     | Type         | Constraints                          |
|-----------|-------------|---------------------------------------|
| id        | INT (PK)    | Auto Increment                        |
| name      | VARCHAR(60) | NOT NULL                              |
| address   | VARCHAR(400)| NOT NULL                              |
| owner_id  | INT (FK)    | References users(id)                  |

### `ratings` table
| Field     | Type       | Constraints                           |
|-----------|-----------|----------------------------------------|
| id        | INT (PK)  | Auto Increment                         |
| user_id   | INT (FK)  | References users(id)                   |
| store_id  | INT (FK)  | References stores(id)                  |
| rating    | INT       | CHECK (rating BETWEEN 1 AND 5)         |

---

##  Authentication & Security
- JWT-based authentication for login sessions.  
- Bcrypt password hashing.  
- Role-based authorization for APIs.  

---

## Installation & Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/store-rating-platform.git
   cd store-rating-platform
