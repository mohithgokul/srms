# SRMS
A modular C++ Student Management System featuring multi-role access (Admin/Staff/Student/Guest), file-based data storage, serialization, attendance/marks management, CSV export, backups, and audit logging. Demonstrates structured programming, persistent storage, and console-based UI design.

✨ Key Features at a Glance
Student Records: Stores essential data like 🆔 ID, 👤 Name, 🏢 Department, 📧 Email, 🔒 Password, 🤸 Club, 🎓 Semester Result (e.g., A/F), and scores for three subjects: Coding, C++, and DAA (Attendance % and Marks).

Data Safety: All data is saved in a file (students.txt). Changes by Admin/Staff create a separate backup file for the specific student (backup_ID.txt) and record the action in an activity log (activity_log.txt) with a timestamp ⏰.

System Dashboard: Both Admin and Staff can view key statistics like total students, average attendance for all subjects, and the overall pass percentage (displayed on their menu screens).

CSV Export: Admins can easily export all student data into a spreadsheet-friendly .csv file for external analysis.

  Role                      Primary Functions

👑 Admin    "Full Control: Add ➕, Edit ✏️ (any detail), View all/single student, Export Data (CSV), View Dashboard."

🧑‍🏫 Staff    "Academic Update: Edit Attendance and Marks only, View all/single student, View Dashboard."

🧑‍🎓 Student  "Self View: Log in to view their full profile (all marks, attendance, and personal details)."

🚶 Guest    "Basic View: Log in to view only the basic details (ID, Name, Dept, Email) of any student."

🔑 Default Credentials (How to Log In)
    Role              Username / ID               Password

👑 Admin                 admin                   admin123

🧑‍🏫 Staff                 staff                   staff123

🚶 Guest                 guest                   guest123

🧑‍🎓 Student   (Use an existing Student ID)  (Student's corresponding password)

💻 How to Use the System

Run the Program: Execute the compiled C++ file (sms.exe or ./sms).

Choose a Role: Select the number corresponding to the role you want (1-5) from the main menu.

Log In: Enter the required credentials (see table above).

Follow the Menu: Navigate the menu specific to your role. For example, if you are Admin, you will see options to Add, Edit, View, or Export data.

Press Enter to Continue: After every action, the screen will prompt you to press Enter to continue, keeping the workflow clear and organized.
