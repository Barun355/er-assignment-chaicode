# Fitness Coaching Platform Database

A database design for an online fitness coaching platform where trainers manage clients, sell subscription plans, conduct sessions, track progress, and handle payments.

---

## 🚀 Features

- User (client) and trainer management
- Subscription plans with duration and pricing
- Session-based consultations
- User enrollments in plans and sessions
- Trainer notes for personalized coaching
- Payment tracking for subscriptions and sessions
- Progress tracking (weight, body fat, feedback)

---

## 📦 Core Entities

- **Users**  
  Stores client information like name, age, gender, and initial fitness data (height, weight, body fat).

- **Trainers**  
  Stores trainer details who guide users through plans and sessions.

- **Subscription Plans**  
  Defines long-term fitness programs with fees, duration, and description.

- **User Subscriptions**  
  Tracks which user has taken which plan, including start date, expiry, and status.

- **Sessions**  
  Represents one-time or short-term consultations or training sessions.

- **User Sessions**  
  Maps users to sessions they have enrolled in.

- **Trainer Notes**  
  Stores personalized notes given by trainers to users (linked optionally to a plan or session).

- **Payments**  
  Tracks payments for both subscriptions and sessions, including method, provider ID, and status.

- **Progress**  
  Tracks user fitness updates like weight, height, body fat percentage, and trainer feedback.

---

## 🔗 Relationships

- User --> User Subscriptions (1:M)
- User --> User Sessions (1:M)
- User --> Trainer Notes (1:M)
- User --> Progress (1:M)

- Trainer --> Users (1:M)
- Trainer --> Trainer Notes (1:M)
- Trainer --> Sessions (1:M)
- Trainer --> Progress (1:M)

- Subscription Plan --> User Subscriptions (1:M)

- Session --> User Sessions (1:M)

- User Subscription --> Payments (1:1 or 1:M)
- User Session --> Payments (1:1 or 1:M)
