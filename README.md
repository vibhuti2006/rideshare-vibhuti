# 🚀 RideShare Backend – Mini Project  
### **Author:** *Vibhuti Bhatnagar*  
### **GitHub:** [vibhuti2006](https://github.com/vibhuti2006)

---

## 📌 Project Overview

This is a mini **Ride Sharing Backend** built using:

- Spring Boot  
- MongoDB  
- JWT Authentication  
- BCrypt Password Hashing  
- DTO-based Input Validation  
- Global Exception Handling  
- Clean Service → Repository Architecture  

This project covers:

✔ Mongo Repository  
✔ DTOs + Validation  
✔ JWT login & authorization  
✔ Layered architecture  
✔ Role-based access control  

---

## 🗂 Entities & Relationships

### 👤 User Entity

| Field | Type | Description |
|-------|--------|-------------|
| id | String | MongoDB ObjectId |
| username | String | Unique username |
| password | String | BCrypt hashed password |
| role | String | `ROLE_USER` or `ROLE_DRIVER` |

---

### 🚕 Ride Entity

| Field | Type | Description |
|-------|--------|-------------|
| id | String | Ride ID |
| userId | String | Passenger ID |
| driverId | String (optional) | Driver ID |
| pickupLocation | String | Pick-up point |
| dropLocation | String | Destination |
| status | String | `REQUESTED`, `ACCEPTED`, `COMPLETED` |
| createdAt | Date | Timestamp |

---

### 🔗 Relationship Diagram

```
 USER (ROLE_USER)        DRIVER (ROLE_DRIVER)
        │                          │
        │  requests                │ accepts
        ▼                          ▼
      ┌──────────────────────────────────────────────┐
      │                    RIDE                      │
      ├──────────────────────────────────────────────┤
      │ userId   → USER.id                           │
      │ driverId → DRIVER.id                          │
      │ status   → REQUESTED / ACCEPTED / COMPLETED   │
      └──────────────────────────────────────────────┘
```

---

## 📁 Folder Structure

```
src/
 ├── main/
 │    ├── java/
 │    │     └── org/example/rideshare/
 │    │           ├── model/
 │    │           ├── repository/
 │    │           ├── service/
 │    │           ├── controller/
 │    │           ├── config/
 │    │           ├── dto/
 │    │           ├── exception/
 │    │           └── util/
 │    └── resources/
 │            └── application.properties
```

---

## ✅ Features Implemented

### 1️⃣ User Registration & Login (JWT)

Endpoints:

- `POST /api/auth/register`
- `POST /api/auth/login`

Rules:

- Password is encoded using **BCrypt**
- Login returns **JWT token**
- Role must be `ROLE_USER` or `ROLE_DRIVER`

---

### 2️⃣ Request a Ride (Passenger)

**POST** `/api/v1/rides`

Body:
```json
{
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar"
}
```

Rules:

- Only **ROLE_USER** can request  
- Status → `REQUESTED`  
- userId = logged-in user  

---

### 3️⃣ Driver: View Pending Ride Requests

**GET** `/api/v1/driver/rides/requests`

Returns rides where status = `REQUESTED`.

---

### 4️⃣ Driver: Accept Ride

**POST** `/api/v1/driver/rides/{rideId}/accept`

Rules:

- Only **ROLE_DRIVER**  
- Ride must be `REQUESTED`  
- Set driverId and update status → `ACCEPTED`  

---

### 5️⃣ Complete Ride

**POST** `/api/v1/rides/{rideId}/complete`

Rules:

- Must be in `ACCEPTED` state  
- Status → `COMPLETED`  

---

### 6️⃣ User: View Own Rides

**GET** `/api/v1/user/rides`

Filters rides by the logged-in user.

---

## 🛡 Input Validation (DTO)

Example DTO:

```java
public class CreateRideRequest {
    @NotBlank(message = "Pickup is required")
    private String pickupLocation;

    @NotBlank(message = "Drop is required")
    private String dropLocation;
}
```

Annotations used:

- `@NotBlank`
- `@Size`
- `@Valid`

---

## ⚠️ Global Exception Handling

Folder:

```
exception/
 ├── GlobalExceptionHandler.java
 ├── NotFoundException.java
 └── BadRequestException.java
```

Example Error Response:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Pickup is required",
  "timestamp": "2025-01-20T12:00:00Z"
}
```

---

## 🔐 JWT Authentication

Every request must include:

```
Authorization: Bearer <token>
```

Token contains:

- username  
- role  
- issuedAt  
- expiry  

---

## 📊 API Summary

| Role | Endpoint | Action |
|------|----------|--------|
| PUBLIC | /api/auth/register | Register new user |
| PUBLIC | /api/auth/login | Login & get JWT |
| USER | /api/v1/rides | Create ride |
| USER | /api/v1/user/rides | View own rides |
| DRIVER | /api/v1/driver/rides/requests | View pending rides |
| DRIVER | /api/v1/driver/rides/{id}/accept | Accept ride |
| USER/DRIVER | /api/v1/rides/{id}/complete | Complete ride |

---

## 🧪 Basic cURL Commands

### Register User
```sh
curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" -d '{"username":"john","password":"1234","role":"ROLE_USER"}'
```

### Register Driver
```sh
curl -X POST http://localhost:8081/api/auth/register -H "Content-Type: application/json" -d '{"username":"driver1","password":"abcd","role":"ROLE_DRIVER"}'
```

### Login
```sh
curl -X POST http://localhost:8081/api/auth/login -H "Content-Type: application/json" -d '{"username":"john","password":"1234"}'
```

### Create Ride
```sh
curl -X POST http://localhost:8081/api/v1/rides -H "Authorization: Bearer <token>" -d '{"pickupLocation":"A","dropLocation":"B"}'
```

---

## Author 

Vibhuti Bhatnagar