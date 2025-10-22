🌐 OAuth2 Integration with Google & GitHub
A Spring Boot web application that supports OAuth2 Login using Google and GitHub.
Users can sign in with their external accounts, automatically register on first login, and manage their personal profile (display name and bio).
This project demonstrates Spring Security OAuth2, JPA persistence, and a simple Thymeleaf-based UI.
________________________________________
✨ Features
•	🔑 Login using Google or GitHub (OAuth2)
•	🧾 Auto-create user record on first login
•	💾 Persist users via Spring Data JPA
•	🧍 Profile view and edit (name, bio)
•	🔒 CSRF protection and secure logout
•	🧠 In-memory H2 database for development
•	🛠️ Ready for MySQL or PostgreSQL migration
________________________________________
🧰 Tech Stack
Layer	Tools / Frameworks
Backend	Spring Boot 3.3.x, Spring Security, OAuth2 Client, JPA
Database	H2 (dev) / MySQL or PostgreSQL (prod)
Frontend	Thymeleaf templates (HTML/CSS)
Build Tool	Maven
Language	Java 17+
________________________________________
🏗️ System Overview
+------------------------------+
|          Frontend            |
|  (Thymeleaf HTML Pages)      |
+--------------+---------------+
               |
               ▼
+------------------------------+
|      Spring Boot Backend     |
|------------------------------|
| Controllers: Home, Profile   |
| Services: OAuth2UserService  |
| Security: OAuth2 Login, CSRF |
| Persistence: JPA Repositories|
+--------------+---------------+
               |
               ▼
+------------------------------+
|         Database Layer        |
|  Tables: users, auth_providers|
+------------------------------+
________________________________________
🗂️ Project Structure
src/
├─ main/java/edu/cit/jefferazcona/oauth2integration/
│   ├─ Oauth2integrationApplication.java
│   ├─ config/SecurityConfig.java
│   ├─ controller/
│   │   ├─ HomeController.java
│   │   └─ ProfileController.java
│   ├─ model/
│   │   ├─ User.java
│   │   └─ AuthProvider.java
│   ├─ repository/
│   │   ├─ UserRepository.java
│   │   └─ AuthProviderRepository.java
│   └─ service/
│       └─ CustomOAuth2UserService.java
├─ main/resources/
│   ├─ templates/
│   │   ├─ home.html
│   │   └─ profile.html
│   └─ application.properties
└─ test/
________________________________________
⚙️ Setup & Run Instructions
1️⃣ Clone this repository
git clone https://github.com/<your-username>/oauth2integration.git
cd oauth2integration
2️⃣ Create OAuth2 Credentials
You’ll need credentials from:
•	Google → Google Cloud Console
•	GitHub → GitHub Developer Settings
Set them as environment variables:
PowerShell (Windows)
setx GOOGLE_CLIENT_ID "your-google-client-id"
setx GOOGLE_CLIENT_SECRET "your-google-client-secret"
setx GITHUB_CLIENT_ID "your-github-client-id"
setx GITHUB_CLIENT_SECRET "your-github-client-secret"
macOS / Linux (bash)
export GOOGLE_CLIENT_ID=your-google-client-id
export GOOGLE_CLIENT_SECRET=your-google-client-secret
export GITHUB_CLIENT_ID=your-github-client-id
export GITHUB_CLIENT_SECRET=your-github-client-secret
________________________________________
3️⃣ Run the application
mvn spring-boot:run
Visit: 👉 http://localhost:8080
________________________________________
🔗 Endpoints Overview
Method	Endpoint	Description
GET	/	Home page with login options
GET	/profile	View logged-in user's profile
POST	/profile	Update display name & bio
GET	/logout	Logout and redirect to home
GET	/h2-console	H2 database console (dev mode)
________________________________________
🧱 Database Schema
Table: users
Column	Type	Description
id	BIGINT	Primary key
email	VARCHAR	Unique email
display_name	VARCHAR	Display name
avatar_url	VARCHAR	Profile picture
bio	TEXT	User bio
created_at	DATETIME	Created timestamp
updated_at	DATETIME	Updated timestamp
Table: auth_providers
Column	Type	Description
id	BIGINT	Primary key
provider	VARCHAR	GOOGLE or GITHUB
provider_user_id	VARCHAR	ID from OAuth provider
provider_email	VARCHAR	Provider email
user_id	BIGINT (FK)	Linked user
________________________________________
🧩 Example Data
Provider	Email	Display Name
Google	johndoe@gmail.com	John Doe
GitHub	octocat@github.com
The Octocat
________________________________________
🧠 Developer Notes
•	H2 Console: http://localhost:8080/h2-console
•	JDBC URL: jdbc:h2:mem:testdb
•	Login with Google or GitHub to auto-create your account.
________________________________________
👨‍🏫 Instructor Access
Please add Sir Eric Revilleza as a collaborator:
•	GitHub: https://github.com/citu-ericrevilleza
•	Email: citu.ericrevilleza@gmail.com
________________________________________
📦 Submission Checklist
•	✅ GitHub repository link
•	✅ Demo video link
•	✅ Architecture diagram (included above or as image)
________________________________________
🏆 Grading Rubric
Criteria	Points
OAuth2 Integration (Google & GitHub)	35
User Creation & Persistence	20
Security & Access Control	15
Profile Management	15
Code Quality & Documentation	15
Total	100
________________________________________
✍️ Author
Jeffer Azcona
edu.cit.jefferazcona.oauth2integration

