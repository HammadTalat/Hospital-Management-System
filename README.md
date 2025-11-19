# Hospital Management System

A comprehensive desktop-based Hospital Management System built with C++/CLI and Windows Forms, designed to streamline hospital operations including patient registration, appointment scheduling, doctor records management, billing, and medical reporting.

---

## 📋 Problem / Objective

### Problem Statement
Hospitals often face challenges managing large volumes of patient data, appointment schedules, doctor records, prescriptions, and billing information. Manual or disorganized record-keeping systems lead to inefficiencies, errors, data loss, and poor patient experience.

### Objective
This Hospital Management System aims to:
- **Centralize Data Management**: Store and manage patient, doctor, and appointment records in an organized manner
- **Improve Operational Efficiency**: Enable quick access to medical records, prescriptions, and billing information
- **Enhance User Experience**: Provide role-based access for patients, receptionists, and administrators
- **Ensure Data Accuracy**: Minimize human errors in data entry and retrieval through automated validation
- **Facilitate Better Healthcare**: Enable doctors and staff to make informed decisions with readily available patient information

---

## 🛠️ Tech Stack / Tools Used

### Programming Language
- **C++/CLI** - The primary language for application logic and Windows Forms integration

### Framework & UI
- **Windows Forms (WinForms)** - GUI framework for creating the desktop application interface
- **.NET Framework 4.7.2** - Runtime environment for managed C++ code

### Development Tools
- **Microsoft Visual Studio 2022** - IDE (Platform Toolset v143)
- **Visual C++** - Compiler with CLR support

### Data Storage
- **Text Files (.txt)** - File-based storage system for:
  - Patient records (`Patient/login.txt`)
  - Doctor records (`DoctorsInformation.txt`)
  - Appointments (`Appointment.txt`)
  - Prescriptions (`prescription.txt`)
  - Bills (`Bill Payment.txt`)
  - Feedback (`Feedback.txt`)
  - Reports (`Report.txt`)

### Project Configuration
- **MSBuild** - Build system for Visual Studio projects
- **Windows SDK 10.0** - Windows development libraries

---

## ✨ Features

### Role-Based Access Control
The system provides three distinct user roles with specific functionalities:

#### 🏥 Admin Features
- ✅ Add, update, view, and delete doctor/receptionist records
- ✅ View all patient records
- ✅ View all appointments
- ✅ View bill payment history
- ✅ View patient feedback
- ✅ Comprehensive access to all system data

#### 👨‍⚕️ Receptionist Features
- ✅ Patient registration and management
  - Add new patients
  - Update patient information
  - Delete patient records
  - View all patient records
- ✅ Appointment management
  - Schedule appointments
  - Update appointments
  - Delete appointments
  - View all appointments
- ✅ Medical operations
  - Advise prescriptions
  - Update prescriptions
  - Generate lab reports

#### 🧑‍⚕️ Patient Features
- ✅ View personal appointments
- ✅ View prescriptions
- ✅ View lab results/reports
- ✅ Bill payments management
- ✅ Submit feedback

### Core Functionalities
- 📝 **Patient Records Management**: Complete CRUD operations for patient data including personal info, medical history, and contact details
- 📅 **Appointment Scheduling**: Date/time-based appointment system with doctor-patient mapping
- 💊 **Prescription Management**: Digital prescription tracking with medicine details
- 🧪 **Lab Reports**: Generate and view medical test results
- 💳 **Billing System**: Track and manage patient bills and payment status
- 📊 **Feedback System**: Collect and review patient feedback for quality improvement
- 🔐 **Secure Authentication**: Role-based login system with password protection
- ✔️ **Data Validation**: Input validation for age, gender, mobile numbers, and unique IDs

---

## 🚀 How to Run the Project

### Prerequisites

Before running this project, ensure you have the following installed:

1. **Microsoft Visual Studio** (2019 or 2022)
   - Download from: https://visualstudio.microsoft.com/
   - During installation, select:
     - ✅ **Desktop development with C++**
     - ✅ **.NET desktop development**
     - ✅ **C++/CLI support**

2. **Windows Operating System**
   - Windows 10 or Windows 11 (64-bit recommended)

3. **Windows SDK**
   - Windows 10 SDK (should be included with Visual Studio)

### Installation & Setup

#### Step 1: Clone or Download the Project
```bash
# If using Git
git clone <repository-url>

# Or download as ZIP and extract
```

#### Step 2: Navigate to Project Directory
```bash
cd "c:\BS(SE) FAST\ALL_PROJECTS\2nd_sem_OOP_HospitalProject\Windoform"
```

#### Step 3: Verify Data Files
Ensure the following folders and files exist (they should be created automatically):
```
Windoform/
├── Admin/
│   └── login.txt          # Admin credentials
├── Patient/
│   └── login.txt          # Patient records
├── Receptionist/
│   └── login.txt          # Receptionist credentials
├── Appointment.txt        # Appointment records
├── Bill Payment.txt       # Billing information
├── DoctorsInformation.txt # Doctor records
├── Feedback.txt           # Patient feedback
├── prescription.txt       # Prescription data
└── Report.txt             # Lab reports
```

**Default Login Credentials** (if files don't exist, create them):

`Admin/login.txt`:
```
admin1,admin123
```

`Patient/login.txt`:
```
patient1,1234,Laiba,female,18,Depression,Panadol,Gulberg,02327439876
```

`Receptionist/login.txt`:
```
receptionist1,recep123
```

#### Step 4: Open the Solution
1. Navigate to the `Windoform` folder
2. Double-click `Windoform.sln` to open in Visual Studio
3. Wait for Visual Studio to load all project files

#### Step 5: Configure Build Settings
1. In Visual Studio, select **Build Configuration**:
   - For testing: Select **Debug | x64** (recommended)
   - For production: Select **Release | x64**

2. Verify Platform Toolset:
   - Right-click project → **Properties**
   - **Configuration Properties** → **General**
   - Platform Toolset: **v143** (Visual Studio 2022)
   - Target Framework: **.NET Framework 4.7.2**
   - CLR Support: **Common Language Runtime Support**

#### Step 6: Build the Project
```bash
# Option 1: Using Visual Studio
# Press F7 or go to Build → Build Solution

# Option 2: Using Developer Command Prompt
msbuild Windoform.sln /p:Configuration=Debug /p:Platform=x64
```

#### Step 7: Run the Application
```bash
# Option 1: From Visual Studio
# Press F5 (Debug mode) or Ctrl+F5 (Run without debugging)

# Option 2: Run the executable directly
cd "x64\Debug\"
.\Windoform.exe
```

### Running the Application

1. **Launch Screen**: Select your role:
   - **Login By Patient**
   - **Login By Receptionist**
   - **Login By Admin**

2. **Login**: Enter credentials based on your role

3. **Dashboard**: Access role-specific features from the home screen

### Common Issues & Troubleshooting

#### Issue 1: "Missing .NET Framework"
**Solution**: Install .NET Framework 4.7.2 from Microsoft's website

#### Issue 2: "Cannot open .sln file"
**Solution**: Ensure you have Visual Studio with C++ workload installed

#### Issue 3: "Build Errors - CLR Support"
**Solution**: 
- Right-click project → Properties
- C/C++ → General → Common Language Runtime Support → Set to `/clr`

#### Issue 4: "Text files not found"
**Solution**: 
- Manually create the folder structure (Admin/, Patient/, Receptionist/)
- Create empty `.txt` files as mentioned in Step 3

#### Issue 5: "Access Denied Errors"
**Solution**: 
- Run Visual Studio as Administrator
- Check file permissions for the project directory

---

## 📊 Project Structure

```
Windoform/
├── Admin/                      # Admin user data
├── Patient/                    # Patient records
├── Receptionist/              # Receptionist data
├── Debug/                     # Debug build output
├── x64/                       # 64-bit build output
│   └── Debug/                 # Debug executables and resources
├── MainForm.h/cpp            # Entry point and role selection
├── LoginForm.h/cpp           # Patient login
├── LoginFormA.h              # Admin login
├── LoginFormR.h              # Receptionist login
├── SignupForm.h/cpp          # Patient registration
├── PatientHome.h/cpp         # Patient dashboard
├── AdminHome.h/cpp           # Admin dashboard
├── ReceptionistHome.h/cpp    # Receptionist dashboard
├── Header1.h                 # User & Appointment classes
├── Header2.h                 # Patient class with CRUD operations
├── Appointment*.h            # Appointment management forms
├── BillPay*.h                # Billing forms
├── ViewPrescription.h        # Prescription viewer
├── GenerateReport.h          # Report generation
├── GiveFeedBack.h            # Feedback form
├── patient_view.h            # View patient records
├── delete_patient.h          # Delete patient records
├── pateint_update.h          # Update patient info
├── Windoform.sln             # Visual Studio solution file
└── Windoform.vcxproj         # Visual C++ project file
```

---

## 📸 Sample Output / Screenshots

> **Note**: Add screenshots here to showcase:
> - Login screen with role selection
> - Admin dashboard
> - Receptionist dashboard with appointment scheduling
> - Patient dashboard
> - Patient registration form
> - Appointment management interface
> - Prescription and billing views
> - Reports and feedback forms

### Placeholder for Screenshots:

```
[Main Screen - Role Selection]
[Admin Dashboard]
[Patient Registration Form]
[Appointment Scheduling]
[View Prescriptions]
[Bill Payment System]
[Lab Reports Generator]
```

---

## 🎓 Academic Information

**Course**: Object-Oriented Programming (OOP)  
**Semester**: 2nd Semester  
**Program**: BS Software Engineering  
**Institution**: FAST University

---

## 👥 Contributors

Add your team member names and contributions here:

- **[Your Name]** - Project Lead & Backend Development
- **[Team Member 2]** - UI/UX Design & Frontend
- **[Team Member 3]** - Testing & Documentation

---

## 📝 License

This project was created for educational purposes as part of a university course assignment.

---

## 🤝 Contributing

This is an academic project. If you'd like to suggest improvements:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

---

## 📧 Contact

For questions or support regarding this project, please contact:
- **Email**: [your-email@example.com]
- **GitHub**: [your-github-username]

---

## 🔮 Future Enhancements

Potential improvements for future versions:
- 🗄️ Migration to proper database (SQL Server/MySQL)
- 🌐 Web-based interface for remote access
- 📱 Mobile application support
- 🔔 Email/SMS notification system
- 📈 Advanced analytics and reporting dashboards
- 🔒 Enhanced security with encryption
- 🏥 Integration with medical devices and lab equipment
- 📅 Calendar integration for appointment reminders
- 💾 Cloud backup and synchronization

---

**⭐ If you find this project helpful, please give it a star!**

---

*Last Updated: November 2025*
