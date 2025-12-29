# Personal Task Manager

## 📌 Project Overview

The **Personal Task Manager** is a Python-based application designed to help users efficiently manage their daily tasks. It allows users to create, store, view, and manage tasks using a database, with additional functionality for sending email notifications or reminders.

This project is suitable for personal use and for learning purposes, especially for understanding Python-based task management systems, database integration, and basic email automation.

---

## ✨ Features

* Add new tasks
* View existing tasks
* Update or delete tasks
* Store tasks securely using a database
* Send email notifications or reminders for tasks
* Simple and user-friendly interface (using templates)

---

## 🛠️ Technologies Used

* **Python** – Core application logic
* **SQLite / SQL** – Database for storing tasks
* **HTML & CSS** – Frontend templates
* **Flask (assumed)** – Web framework
* **SMTP / Email Libraries** – For sending task reminders

---

## 📂 Project Structure

```
Personal_TaskManager/
│
├── main1.py           # Main application file
├── databases.py       # Database connection and operations
├── sentemail.py       # Email notification functionality
├── data.sql           # SQL file for database setup
├── templates/         # HTML templates
├── static/            # CSS and static files
└── README.md          # Project documentation
```

---

## 🚀 How to Run the Project

1. **Clone the repository**

```bash
git clone https://github.com/sriya2004/Personal_TaskManager.git
```

2. **Navigate to the project folder**

```bash
cd Personal_TaskManager
```

3. **Install required dependencies**

```bash
pip install -r requirements.txt
```

*(If `requirements.txt` is not present, install Flask and other required libraries manually.)*

4. **Run the application**

```bash
python main1.py
```

5. **Open in browser**

```
http://127.0.0.1:5000/
```

---

## 📧 Email Configuration

To enable email notifications:

* Update email credentials in `sentemail.py`
* Allow less secure app access or use an app password if using Gmail

---

## 🎯 Use Cases

* Personal task tracking
* Learning Python web development
* Understanding database operations
* Implementing email notifications

---

## 📌 Future Enhancements

* User authentication (login/signup)
* Task prioritization
* Due date reminders with scheduling
* Improved UI/UX
* Deployment on cloud platforms

---

## 👩‍💻 Author

**Sriya Badampudi**

---

## 📄 License

This project is for educational purposes. You are free to use and modify it for learning and personal use.

---

⭐ *If you like this project, feel free to give it a star on GitHub!*
