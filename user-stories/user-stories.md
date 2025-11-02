# 🏡 Airbnb Clone – Detailed User Stories

This document outlines detailed **user stories** for the Airbnb Clone backend, covering all **core functionalities**, **technical**, and **non-functional requirements**.

Each story is written using the standard **Agile format**:  
> As a [role], I want to [perform an action], so that [I achieve a goal].

---

## 🧑‍💼 1. User Management

### 1.1 User Registration
**Story:**  
As a new user, I want to create an account as a **guest** or **host**, so that I can access the platform’s features appropriate to my role.

**Acceptance Criteria:**
- A user can register with a **unique email** and password.
- The system stores passwords using **hashing** (e.g., bcrypt).
- The system validates **role** (guest, host, admin).
- Registration returns a **JWT token** for authentication.
- Duplicate emails are rejected.

---

### 1.2 User Login
**Story:**  
As a registered user, I want to **log in using my credentials**, so that I can access my account securely.

**Acceptance Criteria:**
- Login via email and password is supported.
- Users receive a valid **JWT access token** on success.
- Invalid credentials return an error response.
- OAuth login (Google, Facebook) is supported.

---

### 1.3 Profile Management
**Story:**  
As a user, I want to **view and update my profile**, so that my personal details remain accurate and up to date.

**Acceptance Criteria:**
- Users can update profile info: name, phone, profile photo, etc.
- Users can only edit **their own profiles** (authorization enforced).
- Profile updates are validated before saving.
- Updated timestamps (`updated_at`) reflect recent changes.

---

## 🏠 2. Property Listings Management

### 2.1 Add Listings
**Story:**  
As a **host**, I want to **create new property listings**, so that guests can view and book my properties.

**Acceptance Criteria:**
- Hosts can create listings with title, description, location, price, amenities, and photos.
- Required fields must be validated (non-empty).
- Each property is linked to the **host’s user_id**.
- Property creation returns a success message and property_id.

---

### 2.2 Edit/Delete Listings
**Story:**  
As a **host**, I want to **edit or delete my property listings**, so that I can keep my information accurate or remove unavailable listings.

**Acceptance Criteria:**
- Hosts can update existing properties they own.
- Hosts cannot modify or delete properties owned by other users.
- When a property is deleted, related **bookings and reviews** are handled gracefully (cascade or soft-delete).

---

## 🔍 3. Search and Filtering

### 3.1 Search Properties
**Story:**  
As a **guest**, I want to **search for properties** based on location, price, and amenities, so that I can find suitable accommodations.

**Acceptance Criteria:**
- Users can search by:
  - Location
  - Price range
  - Number of guests
  - Amenities
- Results are paginated.
- Searching returns relevant results sorted by popularity or date.

---

### 3.2 Filter and Pagination
**Story:**  
As a **guest**, I want to **filter and browse properties efficiently**, so that I can quickly find what matches my needs.

**Acceptance Criteria:**
- The API supports pagination (`page`, `limit`).
- Filters can be combined (e.g., location + price + Wi-Fi).
- Empty results return an appropriate message.

---

## 📅 4. Booking Management

### 4.1 Booking Creation
**Story:**  
As a **guest**, I want to **book an available property** for specific dates, so that I can confirm my stay.

**Acceptance Criteria:**
- Guests can select start and end dates.
- System checks for date conflicts (no double bookings).
- Bookings are stored with a **status = 'pending'** initially.
- Total price is calculated automatically (based on nights × price_per_night).
- A confirmation notification/email is sent.

---

### 4.2 Booking Confirmation & Status
**Story:**  
As a **host**, I want to **confirm or cancel bookings**, so that I can manage property availability.

**Acceptance Criteria:**
- Hosts can change booking status (pending → confirmed/canceled).
- Guests can cancel bookings within allowed policy.
- Status changes trigger notifications to both guest and host.
- Booking history remains accessible even after cancellation.

---

### 4.3 Booking History
**Story:**  
As a **guest**, I want to **view my booking history**, so that I can track my stays and payments.

**Acceptance Criteria:**
- The system lists all bookings made by the guest.
- Each booking shows status, dates, property, and total cost.
- Past and upcoming bookings are distinguishable.

---

## 💳 5. Payment Integration

### 5.1 Process Payments
**Story:**  
As a **guest**, I want to **make secure payments** for my bookings, so that I can confirm reservations.

**Acceptance Criteria:**
- Payments are processed through Stripe or PayPal.
- The amount matches the total booking cost.
- Payment status and timestamps are stored.
- Failed transactions are logged with error messages.

---

### 5.2 Host Payouts
**Story:**  
As a **host**, I want to **receive payouts automatically** after a successful booking, so that I am compensated for my listing.

**Acceptance Criteria:**
- Hosts receive payouts once booking is confirmed/completed.
- Payment records include the host and guest references.
- Multiple currencies supported (based on configuration).

---

## ⭐ 6. Reviews and Ratings

### 6.1 Guest Reviews
**Story:**  
As a **guest**, I want to **leave reviews and ratings** for properties I stayed in, so that I can share feedback.

**Acceptance Criteria:**
- Reviews link to both `user_id` and `property_id`.
- Ratings are integers (1–5).
- Guests can only review completed bookings.
- Reviews are timestamped and visible to other users.

---

### 6.2 Host Responses
**Story:**  
As a **host**, I want to **reply to guest reviews**, so that I can address feedback.

**Acceptance Criteria:**
- Hosts can reply only to reviews about their own properties.
- Responses are stored and displayed under the original review.

---

## 🔔 7. Notifications System

### 7.1 Booking Notifications
**Story:**  
As a **guest or host**, I want to **receive notifications** about booking confirmations and cancellations, so that I’m always updated.

**Acceptance Criteria:**
- Email and in-app notifications for booking status changes.
- Uses third-party email service (e.g., SendGrid, Mailgun).
- Notifications are recorded in a message log.

---

### 7.2 Payment Notifications
**Story:**  
As a **guest**, I want to **receive confirmation of successful payments**, so that I know my booking is finalized.

**Acceptance Criteria:**
- Payment confirmation email sent upon successful transaction.
- Failed or pending payments also notify the user.

---

## 🧑‍💻 8. Admin Dashboard

### 8.1 User Management
**Story:**  
As an **admin**, I want to **manage users** (activate, deactivate, or delete), so that I can ensure platform integrity.

**Acceptance Criteria:**
- Admin can list, filter, and modify users.
- Admins cannot delete themselves.
- Role-based access control enforced.

---

### 8.2 Listing and Booking Oversight
**Story:**  
As an **admin**, I want to **monitor listings and bookings**, so that I can prevent fraudulent activities.

**Acceptance Criteria:**
- Admin can view all listings, bookings, and payment records.
- Admins can deactivate problematic listings or users.
- Audit logs capture admin actions.

---

## 🛠️ 9. Technical & Non-Functional User Stories

### 9.1 Security
**Story:**  
As a **developer**, I want to **ensure all sensitive data is encrypted**, so that user and payment data remain secure.

**Acceptance Criteria:**
- Passwords are hashed using bcrypt.
- JWT tokens are signed and validated.
- HTTPS enforced in production.

---

### 9.2 Scalability
**Story:**  
As a **system architect**, I want to **design a modular, scalable backend**, so that it can handle increased traffic efficiently.

**Acceptance Criteria:**
- API endpoints modularized by feature (users, bookings, payments, etc.).
- Supports horizontal scaling with load balancers.
- Caching used for frequent queries (Redis).

---

### 9.3 Performance Optimization
**Story:**  
As a **backend engineer**, I want to **implement caching and optimized queries**, so that the app remains performant under load.

**Acceptance Criteria:**
- Caching used for property searches and static content.
- Database queries use indexes for key lookups.
- Slow queries logged and optimized.

---

### 9.4 Testing
**Story:**  
As a **QA engineer**, I want to **write automated tests**, so that I can ensure the API works as expected.

**Acceptance Criteria:**
- Unit tests for core logic.
- Integration tests for API endpoints (pytest).
- Test coverage reports generated in CI pipeline.

---

## ✅ Summary of Roles

| Role | Responsibilities |
|------|------------------|
| **Guest** | Register, search, book, review properties |
| **Host** | List, edit, and manage properties; confirm bookings |
| **Admin** | Monitor and manage users, bookings, and payments |
| **System/Developer** | Ensure secure, scalable, and performant backend |

---

## 📋 Example User Flow

1. Guest registers → searches for a property → books → pays → leaves a review.  
2. Host lists a property → confirms booking → receives payout → responds to reviews.  
3. Admin monitors activity → removes fraudulent users or listings.  

---

**This user story set provides complete functional and non-functional coverage** for the ALX Airbnb project’s backend system, ensuring that both business requirements and technical best practices are addressed.
