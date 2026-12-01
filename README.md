# 🩸 Blood Donor Management System

A full-stack web application designed to connect blood donors with people who need blood. The system allows users to register as **Donors or Receivers**, search for blood donors according to blood group and city, manage donor availability, and post blood requests for patients in need.

The platform aims to make blood donation easier, faster, and more accessible through a centralized web-based system.

---

## 1. Project Overview

The Blood Donor Management System provides a platform where individuals can participate in the blood donation process according to their roles.

Users can register as:

- **Donor:** Individuals willing to donate blood can create and manage their donor profiles, update their availability, and respond to blood requests.
- **Receiver:** Individuals looking for blood can search for available donors and post blood requests by providing patient and hospital details.

The system connects donors and receivers based on blood group and location, helping simplify the process of finding blood donors.

## 2. Key Features

### 🔐 User Authentication
- User registration and login.
- Role-based access for Donors and Receivers.
- Secure authentication using JSON Web Tokens (JWT).
- Protected API routes.

### 🩸 Donor Management
- Register as a blood donor.
- Create and manage donor profiles.
- Update personal information and city.
- Select blood group.
- Update availability status (Available / Unavailable).
- Delete donor profile.

### 🔎 Find Blood Donors
- Search donors by blood group.
- Filter donors by city.
- View donor information.
- Check donor availability.
- Contact donors regarding blood donation.

### 🚨 Blood Request Management
- Create blood requests for patients.
- Provide patient and hospital information.
- Select required blood group and city.
- Specify urgency level:
  - Standard
  - Urgent
  - Critical
- View active blood requests.
- Contact or respond to blood requests.

### 📊 Dashboard
- Centralized dashboard for system activities.
- Overview of available donors.
- Summary of active blood requests.
- Quick access to important features.

### 📱 Responsive User Interface
- Clean and user-friendly interface.
- Teal-based theme (#149B88).
- Light background (#F8FAFC).
- Responsive web layouts.
- Fixed bottom navigation for easy access to main sections.

## 3. User Roles

| Feature | Donor | Receiver |
|---|:---:|:---:|
| Register / Login | ✅ | ✅ |
| Manage Donor Profile | ✅ | ❌ |
| Update Availability | ✅ | ❌ |
| Search Donors | — | ✅ |
| Filter by Blood Group | — | ✅ |
| Filter by City | — | ✅ |
| Create Blood Requests | — | ✅ |
| View Blood Requests | — | ✅ |
| Contact Other Users | ✅ | ✅ |

*Note: Access to features depends on the user's registered role and implemented permissions.*

## 4. Technology Stack

The project uses a decoupled full-stack web architecture, separating the frontend from the backend through RESTful APIs.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface development |
| Build Tool | Vite | Frontend development and bundling |
| Styling | Tailwind CSS | Responsive UI styling |
| Backend | Node.js | Server-side runtime |
| Framework | Express.js | REST API development |
| Database | MongoDB | Data storage |
| ODM | Mongoose | MongoDB schema and database operations |
| Authentication | JWT | Secure user authentication |

## 5. Application Architecture

The application follows a client-server architecture.

**Frontend:** React.js provides the user interface and handles user interactions.

**Backend:** Node.js and Express.js handle business logic, authentication, and API requests.

**Database:** MongoDB stores user profiles, donor information, and blood requests.

**Communication:** The frontend communicates with the backend through RESTful APIs.

### Application Flow

```text
        User
          |
          v
    React Frontend
          |
          v
    RESTful API
          |
          v
    Express.js Server
          |
          v
    MongoDB Database
```

## 6. Main Application Sections

| Section | Description |
|---|---|
| Dashboard | Displays an overview of donors and blood requests. |
| Find Donors | Helps receivers search for donors by blood group and city. |
| Register Donor | Allows donors to create and manage their profiles. |
| Blood Requests | Allows receivers to create and view blood requests. |

## 7. Project Structure

The project is organized into separate frontend and backend directories.

```text
Blood-Donor-Management-System/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── config/
│   ├── package.json
│   └── ...
│
└── README.md
```

*The directory structure above represents a suggested organization. Adjust it to match your actual project folders.*

## 8. Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas account)
- Git

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd Blood-Donor-Management-System
```

### Step 3: Install Frontend Dependencies

```bash
cd frontend
npm install
```

### Step 4: Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### Step 5: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

Replace the placeholder values with your actual configuration.

**Important:** Never upload your `.env` file or expose database credentials and JWT secrets on GitHub.

### Step 6: Run the Backend

```bash
cd backend
npm run dev
```

### Step 7: Run the Frontend

Open another terminal:

```bash
cd frontend
npm run dev
```

Open the local URL provided by Vite in your browser.

## 9. Security

The application incorporates security measures such as:

- JWT-based authentication.
- Protected backend routes.
- Role-based access control.
- Secure environment variable configuration.
- Server-side validation of user input.

## 10. Future Enhancements

Potential improvements for future versions include:

- Email and SMS notifications for emergency blood requests.
- Location-based donor discovery.
- Real-time notifications for new requests.
- Donation history and tracking.
- Admin panel for managing users and requests.
- Integration with hospitals and blood banks.

## 11. Project Objectives

- Make blood donor discovery easier and more accessible.
- Connect blood donors with people requiring blood.
- Reduce the time needed to find suitable donors.
- Encourage voluntary blood donation.
- Provide a centralized platform for managing blood requests.

## 12. Disclaimer

This application is developed as an academic software project. It is intended to facilitate communication between blood donors and receivers. It does not replace medical advice, professional blood-bank services, blood compatibility testing, or hospital procedures.

---

**Developed as a Full-Stack Web Development Project.**

🩸 *Donate Blood. Save Lives.*
