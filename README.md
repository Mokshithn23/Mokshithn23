## Hi there 👋

<!--
**Mokshithn23/Mokshithn23** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
# Hi, I'm Mokshith N 👋

**Java Backend Developer | Spring Boot | REST APIs**

📧 [Email](mailto:nmokshith0001@gmail.com) • [LinkedIn](https://www.linkedin.com/in/n-mokshith) • [GitHub](https://github.com/Mokshithn23)

---

## 👨‍💻 About Me

Information Science graduate from NIE Mysore (2026) with hands-on experience building REST APIs in Java and Spring Boot. Developed member APIs and fine calculation rules during a software development internship. Built personal projects that handle food delivery orders and control access to private group chats.

## 🛠️ Technical Skills

- **Languages:** Java (Core, 8+), SQL
- **Backend:** Spring Boot, Spring Security, Spring Data JPA, JDBC, REST APIs
- **Database and Tools:** MySQL, Maven, Git, GitHub, Postman, JUnit
- **Fundamentals:** Data Structures and Algorithms, OOP, Collections Framework

## 💼 Experience

### Junior Software Developer Intern – YuvaIntern

📅 September 2026 – November 2026

**Project – Library Management System**

- Developed 3 REST endpoints to register members, retrieve their details and update account status. Added input validation and duplicate email checks.
- Implemented overdue fines that exclude Sundays and holidays, allow a grace period and apply each membership tier’s daily rate up to a per-loan limit.
- Learned how Spring Boot controllers, services and repositories work together by tracing member requests and testing how the API handles invalid input, missing records and duplicate registrations.

📜 [View Certificate](https://drive.google.com/file/d/1wEq9QI7tEZavV2jRd-6iNkJFr5tmIhvO/view?usp=sharing)

## 🚀 Projects

### 🍅 Tomato Live – Food Delivery Backend

A delivery service that manages orders from checkout through rider dispatch and delivery.

**Tech Stack:** Java, Spring Boot, Spring Data JPA, PostgreSQL, Redis, RabbitMQ, Docker

- Made order creation idempotent so a client can retry a request after a timeout without placing a second order.
- Implemented an order state machine to reject invalid status changes and recorded each accepted change in the order history.
- Implemented capacity-based rider assignment, allowing each rider to handle up to 2 concurrent orders while preventing multiple riders from accepting the same order.
- Moved rider dispatch to a RabbitMQ worker so the API can confirm an order without waiting for a rider match.

🔗 [GitHub Repository](https://github.com/Mokshithn23/tomato-live) | 🌐 [Live Demo](https://tomato-live-2-91li.onrender.com/docs)

### 🏔️ ChalO – Community-Driven Adventure Platform

A web app where solo travellers discover trips by interest, host adventures and chat with their group.

**Tech Stack:** Java, Spring Boot, Spring Security, Spring Data JPA, MySQL, Thymeleaf

- Designed an 11-table MySQL schema with a unique constraint on each traveller and adventure pair to prevent duplicate join requests.
- Configured separate Spring Security filter chains for travellers and admins, with email login, BCrypt password hashing and role-based access to protected routes.
- Restricted each trip chat to the host and accepted members by checking membership in the service layer.
- Wrote 21 JPQL queries across 9 repositories for trip search, personalised recommendations and unread notification counts. Used fetch joins and grouped counts to reduce database calls on trip pages.

🔗 [GitHub Repository](https://github.com/Mokshithn23/Chalo)

## 🎓 Education

**The National Institute of Engineering, Mysore**  
B.E. in Information Science and Engineering  
December 2023 – May 2026 | CGPA: **8.26**

**Government Polytechnic College, K R Pet**  
Diploma  
December 2020 – June 2023 | CGPA: **8.85**

---

🤝 Open to opportunities in Java Backend Development and Software Engineering.
