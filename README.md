#  NextGenMentor — AI-Driven Mentor-Mentee Matching Platform

**NextGenMentor** is a web-based mentorship platform designed to connect mentees with the most suitable mentors using AI-powered matching algorithms.  
It provides an intelligent, goal-oriented environment where learning and growth thrive through personalized mentor–mentee connections.

---

#  NextGenMentor — AI-Driven Mentor-Mentee Matching Platform

##  How to Run the App

###  Prerequisites
- Docker Desktop installed and running  
- Git (optional)

---

###  Steps to Run

1. **Open Docker Desktop**

2. **In your terminal, navigate to the project folder:**
   
   cd main

3. **Run the following command:**

docker-compose build docker-compose up

4. **Access the System:**

Frontend: http://localhost:5173
Backend API: http://localhost:5000

---

##  Test Accounts

1. **Admin Account:**
   - **Email:** admin@test.com  
   - **Password:** admin123  

2. **Mentee Account:**
   - **Email:** samuelmedra437@gmail.com  
   - **Password:** Samuel@medras123  

3. **Mentor Account:**
   - **Email:** simoncowel30@gmail.com  
   - **Password:** simoncowel#300  

---

##  Features

-  **AI-Based Matching** — Recommends mentors dynamically from the database based on mentee query, prefered mentor experience, and topic. Mentors with a higher rating are given more priorty.  
-  **Seamless Communication** — Integrated chat and video features for mentor–mentee discussions.  
-  **Private Notes & File Sharing** — Secure storage for mentorship notes and resources.  
-  **Goal Tracking** — Set, track, and achieve mentorship goals with a progress dashboard.  
-  **Admin Dashboard** — Monitor user activity, mentorship requests, and analytics.  

## Move env and Docker file back to project folder

- mv ../temp_env back-end/.env
- mv ../temp_docker docker-compose.yml

---




