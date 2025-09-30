# Lab Sample Management – README

## 1. Overview
The Lab Sample Management System is a JSP–Servlet–DAO based web application for managing lab samples.

It supports:
- User Management → Register, Login, Logout
- Sample Management → Add, View, Update Status, Delete

Session handling ensures that logged-in user details are passed across JSPs.

## 2. Workflow (Servlet + JSP)

### User Login and Session Handling
- User logs in via **UserLogin(Servlet)**.
- Login validated against **users** table.
- On success:
  - Username is fetched by email.
  - Stored in session with `session.setAttribute("username", username)`.
  - Redirects to **sampleops.jsp**.

👉 `sampleops.jsp` distributes username to:
- **addsample.jsp** → Auto-fills Requested By.

### Add a Sample
- From `sampleops.jsp`, click **Add Sample** → `addsample.jsp` (Requested By auto-filled).
- Submit form → **AddSample(Servlet)** → inserts into **samples** table.

### View Samples
- From `sampleops.jsp`, click **View All Samples** → **ViewSample(Servlet)** → `viewsample.jsp`.
- Supports filtering by status.

### Update Sample Status
- In `viewsample.jsp`, click **Edit** → `updatesamplestatus.jsp`.
- Submit → **UpdateSampleStatus(Servlet)** updates status in DB.
- Redirected via **ViewSample(Servlet)** → `viewsample.jsp`.

### Delete Sample
- In `viewsample.jsp`, click **Delete** → **DeleteSample(Servlet)**.
- Deletes record → Redirects via **ViewSample(Servlet)** → `viewsample.jsp`.

## 3. Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100),
    email VARCHAR(255) NOT NULL UNIQUE,
    u_password VARCHAR(64) NOT NULL,
    phone_number VARCHAR(20)
);
```

### Samples Table
```sql
CREATE TABLE samples (
    sample_id VARCHAR(50) PRIMARY KEY,
    description VARCHAR(255),
    requested_by VARCHAR(100),
    status VARCHAR(50),
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 4. API Endpoints

### User Registration
```
POST /LabSampleManagement/UserRegistration
Body: username, email, u_password, phone_number
```

### User Login
```
POST /LabSampleManagement/UserLogin
Body: email, u_password
```

### User Logout
```
GET /LabSampleManagement/UserLogout
```

### View All Samples
```
GET /LabSampleManagement/ViewSample
```

### View by Status
```
GET /LabSampleManagement/ViewSample?status=In+Progress
```

### Add Sample
```
POST /LabSampleManagement/AddSample
Body: sample_id, description, requested_by, status
```

### Update Sample Status
```
POST /LabSampleManagement/UpdateSampleStatus
Body: sample_id, status
```

### Delete Sample
```
POST /LabSampleManagement/DeleteSample?id=S-001
```

## 5. Quick User Instructions
1. Launch `index.jsp`.
2. Register or Login.
3. Navigate via `sampleops.jsp`.
   - Add Sample → `addsample.jsp`.
   - View Samples → `viewsample.jsp`.
4. In `viewsample.jsp`:
   - Update → change status.
   - Delete → remove sample, refresh list.
5. Logout when done.


## ⚙️ How to Run Locally

### 1. Prerequisites
- Java 17 installed and configured in `JAVA_HOME`
- Eclipse IDE (Enterprise Edition) installed
- Apache Tomcat 9 downloaded and configured in Eclipse
- MySQL (or compatible DB) with `users` and `samples` tables created

### 2. Setup Steps
1. **Clone or Import Project**
   - Open Eclipse IDE
   - OR `File → New → Dynamic Web Project` and copy source code.

2. **Configure Tomcat Server**
   - In Eclipse → Servers tab → New Server
   - Select Apache → Tomcat v9.0 Server
   - Set the Tomcat installation directory
   - Add your project to the server

3. **Configure Database Connection**
   - Open DBConfig.java file.
   - Set your DB credentials:
     ```properties
     db-url=jdbc:mysql://localhost:3306/labsample
     db-username=root
     db-password=yourpassword
	 
	 DRIVER_CLASS = com.mysql.cj.jdbc.Driver
	
     ```
   - Ensure the `users` and `samples` tables exist.

4. **Add MySQL Connector**
   - Copy `mysql-connector-j.jar` into `WebContent/WEB-INF/lib`

5. **Run the Application**
   - Right-click project → Run As → Run on Server
   - Select Tomcat 9 → Start


