# DOTECH — Online Doctor Consultation & Healthcare Management System

## 1. Project Overview

**DOTECH** is a full-featured telehealth mobile application ecosystem developed for Android. It bridges the gap between healthcare seekers (patients) and healthcare providers (independent doctors and multi-department hospitals), enabling virtual medical consultations, appointment scheduling, real-time messaging, video calls, PDF prescriptions, and digital payments.

### Academic Context
- **Institution**: K.S. School of Business Management and Information Technology, Gujarat University
- **Course**: Five Years' Full-Time M.Sc. (CA & IT) Integrated Degree Course — Semester 9
- **Subject**: Mobile Application Software
- **Group ID**: 020
- **Project Members**:
  - **5006** — Devansh Chauhan
  - **5069** — Disha Parsaniya
  - **5035** — Jenish Pokiya

---

## 2. System Architecture & Folder Organization

The system is split into two native Android applications sharing a unified Firebase cloud backend:

```
Dotech_Project/
├── DoTechUser/                  # Patient / User Application
│   ├── app/                     # Package: com.example.dotechuser
│   ├── gradle/
│   ├── build.gradle
│   └── settings.gradle
│
├── DoctorAppUi/
│   └── DoctorAppUi/             # Doctor, Hospital & System Admin Application
│       ├── app/                 # Package: com.example.doctorappui
│       ├── gradle/
│       ├── build.gradle
│       └── settings.gradle
│
├── DoTech_Patient_App.apk       # Compiled Patient APK
├── DoTech_Doctor_Admin_App.apk  # Compiled Doctor & Admin APK
├── DOTECH_Group_id_020.pdf      # Official Project Report (Group ID: 020)
├── build_all.bat                # One-click build script for both APKs
├── HOW_TO_RUN.md                # Installation & usage guide
├── PROJECT_DETAILS.md           # This comprehensive guide
└── README.md                    # Repository overview
```

---

## 3. Application Modules & Role Features

### A. Patient App (`com.example.dotechuser`)
- **Authentication**: Sign up, sign in, email verification, password reset.
- **Home Dashboard (`HomeFragment`)**:
  - Medical categories / specialties carousel (Cardiology, Dermatology, Orthopedics, Pediatrics, etc.).
  - Top-rated doctors and registered hospital lists.
  - Recent consultation shortcuts.
- **Doctor & Hospital Discovery (`DoctorFragment`, `HospitalFragment`)**:
  - Search by specialty, doctor name, and hospital.
  - Detailed doctor profiles: qualifications, consultation fees (message/video), hospital affiliation, patient reviews and ratings.
- **Appointment Booking & Slot Picker (`AppointmentTimeandDateActivity`)**:
  - Interactive calendar week view (`CalendarAdapter`).
  - Dynamic time slot selection (`TimeSlote` & `SloteAdapter`) with visual Available / Selected / Booked indicators.
  - Health problem description and symptom image upload to Firebase Storage.
- **Payment Gateway Integration (`PaymentActivity`)**:
  - **Razorpay** checkout integration (`com.razorpay:checkout:1.6.36`).
  - Automatic appointment confirmation, in-app receipt generation, and Gmail share (`EmailSendActivity`).
- **Live Video Consultation (`MeetingActivity`)**:
  - Hardware-accelerated WebRTC video consultations via synchronized room links.
- **Real-Time In-App Chat (`ChatActivity`)**:
  - Instant text communication with the consulting physician.
- **PDF Prescriptions (`PrescriptionPdfHelper`)**:
  - Native Android A4 PDF medical prescription generation via `FileProvider`.
- **Post-Consultation Review (`DoctorRatingActivity`)**:
  - Star rating and textual feedback stored in Firebase.

---

### B. Doctor / Hospital / Admin App (`com.example.doctorappui`)
A role-based application that dynamically launches into specific interfaces based on account role:

#### 1. Doctor Portal (`com.example.doctorappui.doctor`)
- **Registration & Verification**:
  - Doctor submits registration with medical degree certificates, license, specialization category, consultation fees, and bank account details (IFSC, Account Number).
  - Status starts at `"0"` (Pending Admin Review).
  - Once verified by Admin (`status = "1"`), the doctor receives full dashboard access.
- **Schedule Management (`ManageTimeSlotActivity`, `ScheduleFragment`)**:
  - Configure daily available consultation hours and time slots.
- **Appointment Queue & Patient Management (`PatientListActivity`, `AppointReportActivity`)**:
  - View upcoming, completed, and pending consultations.
  - Access patient symptoms, uploaded medical records, and previous consultation history.
- **Teleconsultation (`MeetingActivity`, `ChatActivity`)**:
  - Launch or join video consultations with patients.
  - Messaging and medical advice/prescription delivery.
- **Earnings & Bank Management (`BankAccountActivity`)**:
  - View consultation earnings and registered banking credentials.

#### 2. Hospital Portal (`com.example.doctorappui.hospital`)
- Hospital registration and verification.
- **Department Management (`DepartmentActivity`)**: Add and manage hospital wings/departments (e.g., ICU, OPD, Surgery, ENT).
- **Doctor Allocation (`AddDepartmentDoctorActivity`, `DepartmentDoctorActivity`)**: Assign affiliated doctors to specific hospital departments.
- View hospital-wide appointment analytics and patient logs.

#### 3. System Admin Portal (`com.example.doctorappui.admin`)
- Accessible only with `type == "admin"` credentials.
- **Admin Dashboard (`AdminMainActivity`)**:
  - Real-time KPI counter widgets (Pending Approvals, Registered Doctors, Registered Hospitals, Total Users).
  - Platform emergency shutdown / maintenance mode switch.
- **Doctor & Hospital Approval Engine (`NewRequestActivity`, `DoctorDataActivity`)**:
  - Inspect full-resolution medical degree certificates before approval.
  - One-click actions: Approve (`status = "1"`), Reject (`status = "reject"`), or Block (`status = "block"`).
- **Specialty Category Management (`AddCategory`)**: Add, update, or remove medical specialties with category icons.
- **User & Payment Oversight (`RegisteredUserActivity`, `AdminPaymentActivity`)**: View total transactions, user queries (`AdminContactUsActivity`), and ratings (`RatingActivity`).

---

## 4. Backend & Cloud Integration

- **Firebase Realtime Database**: `https://dotech-7a869-default-rtdb.firebaseio.com` (Project: `dotech-7a869`)
  - Core database nodes:
    - `/doctor and hospital`: Physician and facility records, credentials, status flags (`0` pending, `1` approved, `reject`, `block`).
    - `/Users`: Registered patient profiles, contact info, personal health stats.
    - `/category`: Medical specializations.
    - `/Appointment`: Hospital booking records, dates, time slots.
    - `/Consultation`: Doctor consultation records, symptoms, medical notes, meet links.
    - `/timeSlot`: Date-wise doctor availability slots.
    - `/rating`: Ratings and written feedback.
    - `/contact_us`: Inquiries and customer support messages.
- **Firebase Authentication**: Email and password authentication with role verification.
- **Firebase Cloud Storage**: `dotech-7a869.firebasestorage.app` (Medical certificates, profile pictures, patient report uploads).
- **WebRTC**: Real-time interactive audio/video calling.
- **Razorpay**: In-app checkout for consultation fees.

---

## 5. Development & Build Specifications

| Component | Doctor App (`DoctorAppUi`) | Patient App (`DoTechUser`) |
|---|---|---|
| **Namespace / App ID** | `com.example.doctorappui` | `com.example.dotechuser` |
| **Compile SDK** | 34 (Android 14) | 34 (Android 14) |
| **Target SDK** | 34 | 34 |
| **Min SDK** | 21 (Android 5.0 Lollipop) | 21 (Android 5.0 Lollipop) |
| **Android Gradle Plugin** | 8.2.1 | 8.3.1 |
| **Gradle Wrapper** | 8.2 | 8.4 |
| **Required Java Version** | **JDK 17 or JDK 21** | **JDK 17 or JDK 21** |
| **View Binding** | Enabled | Enabled |

---

## 6. How to Run the Applications

### Method 1: Using the Automated Build Script
Run `build_all.bat` in the project root:
```cmd
build_all.bat
```
This compiles both APKs and copies them to `DoTech_Patient_App.apk` and `DoTech_Doctor_Admin_App.apk`.

### Method 2: Opening in Android Studio
1. Launch **Android Studio**.
2. Select **Open** and choose either:
   - `DoTechUser` (for Patient app)
   - `DoctorAppUi/DoctorAppUi` (for Doctor & Admin app)
3. Ensure **Gradle JDK** is set to **JDK 17 or JDK 21**.
4. Wait for Gradle Sync to complete and click **Run ('app')**.
