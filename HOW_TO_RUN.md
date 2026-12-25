# HOW TO RUN DOTECH APPLICATIONS

This guide explains how to install, run, and test both DOTECH applications (**Patient App** and **Doctor & Admin App**) on your Android phone or laptop.

---

## 1. Ready-to-Install APK Files

Both APKs are compiled and located in the project root directory:

| Application | File | App Name on Phone | Description |
|---|---|---|---|
| **Patient App** | `DoTech_Patient_App.apk` | **DoTech - Patient** | For patients to browse doctors by specialty, book consultations with dynamic time slots, and view Ahmedabad hospitals. |
| **Doctor & Admin App** | `DoTech_Doctor_Admin_App.apk` | **DoTech - Doctor & Admin** | For Doctors, Hospitals, and **Platform Administrators** to approve doctor registrations and manage operations. |

---

## 2. Distinct Portals & Automatic Smart Redirection

To eliminate any confusion when installing both apps on the same phone:

1. **Distinct Launcher Names**:
   - The Patient app icon is labeled **`DoTech - Patient`**.
   - The Doctor & Admin app icon is labeled **`DoTech - Doctor & Admin`**.
2. **On-Screen Portal Labels**:
   - The Patient sign-in screen clearly says: **`Patient Portal`**.
   - The Doctor & Admin sign-in screen clearly says: **`Doctor & Admin Portal`**.
3. **Automatic Cross-App Switching**:
   - If you enter an **Admin** or **Doctor** account into the Patient app, it guides/redirects to the Doctor & Admin app.
   - If you enter a **Patient** account into the Doctor & Admin app, it guides/redirects to the Patient app.

---

## 3. Working Login Credentials

### A. Admin Accounts (Use in **DoTech - Doctor & Admin**)
| Admin Name | Email | Password | Role |
|---|---|---|---|
| **Arvind Pokiya** | `pokiyaarvindbhai@gmail.com` | `Jenish@123` | **Platform Administrator** |
| **Jensi Pokiya** | `admin@dotech.com` | `Admin@123` | **Platform Administrator** |
| **DoTech Admin** | `consultation296@gmail.com` | `dotech@123` | **Platform Administrator** |

### B. Patient Account (Use in **DoTech - Patient**)
| Name | Email | Password | Role |
|---|---|---|---|
| **Jenish Pokiya** | `2004jenishpokiya@gmail.com` | `Jenish@2784` | **Patient** |

### C. Pre-Approved Doctor & Tested Hospitals
| Name | Email | Password | Role / Location |
|---|---|---|---|
| **Dr. Jensi Pokiya** | `jensipokiya@gmail.com` | `Jenish@2784` | Doctor (Cardiologist, Ahmedabad) |
| **KD Hospital Ahmedabad** | `kdhospital.ahmedabad@gmail.com` | `Jenish@2784` | S.G. Highway, Vaishnodevi Circle, Ahmedabad |
| **Apollo Hospital Ahmedabad** | `apollo.ahmedabad@gmail.com` | `Jenish@2784` | Bhat GIDC Estate, Gandhinagar - Ahmedabad |

---

## 4. Building & Installing

### Build Both APKs from Source
```cmd
build_all.bat
```

### Install via ADB
```cmd
adb install -r DoTech_Patient_App.apk
adb install -r DoTech_Doctor_Admin_App.apk
```

---

## 5. Clean Workspace Structure
```
Dotech_Project/
├── DoTechUser/                    # Patient Android App source project
├── DoctorAppUi/                   # Doctor, Hospital & Admin App source project
├── DoTech_Patient_App.apk         # Ready-to-install Patient APK
├── DoTech_Doctor_Admin_App.apk    # Ready-to-install Doctor & Admin APK
├── DOTECH_Group_id_020.pdf        # Official Group 020 Report
├── build_all.bat                  # Clean build script for both apps
├── HOW_TO_RUN.md                  # Installation and user guide
├── PROJECT_DETAILS.md             # Architecture & technical details
└── README.md                      # Repository overview
```
