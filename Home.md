Welcome to the Software-Project-SWP---Team-7 wiki!

---

## Project Activity and Time Tracking Software

### Overview

The **Project Activity and Time Tracking Software** is designed to help teams track project activities, manage time efficiently, and analyze productivity. It supports project management, activity logging, project diaries, and data visualization.

---

### Features

- **Project Management**: Create and manage projects with iterations, milestones, and team member assignments.
- **Activity Tracking**: Log activities with specific categories and time spent.
- **Hierarchical Categories**: Define custom activity categories for detailed tracking.
- **Project Diary**: Record objectives, challenges, and solutions for each activity.
- **Time Analysis and Visualization**: View team time contributions, activity data, and iteration tracking.
- **Data Export**: Export reports in CSV, PDF, or Excel formats.
- **User Authentication**: Role-based access control for admins, project managers, and team members.
- **Notification System**: Task reminders and inactivity alerts.

---

### Technology Stack

- **Backend**: Java (Spring Boot)
- **Frontend**: JSP/Thymeleaf or React.js (for a modern UI)
- **Database**: PostgreSQL or MySQL
- **Build Tool**: Maven or Gradle
- **Data Visualization**: JFreeChart or D3.js for graphs and charts
- **Exporting Tools**: Apache POI for Excel, iText for PDF

---

### Installation

Follow these instructions to set up the project locally.

#### 1. Clone the repository
```bash
git clone https://github.com/yourusername/Project-Activity-Tracker.git
cd Project-Activity-Tracker
```

#### 2. Set up the backend

1. **Install Java (JDK 17 or later)**: Ensure you have the latest Java Development Kit installed.
2. **Install Maven/Gradle**: Depending on your build tool, ensure that Maven or Gradle is installed.
3. **Database Setup**: Set up your PostgreSQL/MySQL database.
    - Create a new database for the project.
    - Run the SQL scripts in `/scripts/setup_db.sql` to create necessary tables.
4. **Configure environment variables**:
    - Set up your `application.properties` file (for Spring Boot):
      ```properties
      spring.datasource.url=jdbc:postgresql://localhost:5432/your_db
      spring.datasource.username=your_username
      spring.datasource.password=your_password
      ```
5. **Build and run the project**:
    - If using **Maven**:
      ```bash
      mvn clean install
      mvn spring-boot:run
      ```
    - If using **Gradle**:
      ```bash
      gradle build
      gradle bootRun
      ```

#### 3. Set up the frontend

- **Option 1**: Using JSP/Thymeleaf
    - The frontend will be integrated within the Java Spring Boot project using JSP or Thymeleaf templates.
    - No separate setup needed.
  
- **Option 2**: Using React.js (for a modern UI)
    - Navigate to the `frontend` directory (if applicable).
    - Install frontend dependencies:
      ```bash
      cd frontend
      npm install
      ```
    - Run the development server:
      ```bash
      npm start
      ```

---

### Usage

1. Visit `http://localhost:8080` in your browser.
2. Log in with your credentials or create a new account.
3. Create a new project, organize it into iterations, and start tracking activities.
4. Access reports and analyze time data through the dashboard.

---

### Roadmap

1. **Phase 1**: Core functionality – User login, project creation, and activity tracking.
2. **Phase 2**: Iteration management, project diary, and time analysis.
3. **Phase 3**: Data visualization and export functionality.
4. **Phase 4**: Notifications, mobile optimization, and additional refinements.

---

### Contributing

We welcome contributions from the community! To contribute:

1. Fork the repository.
2. Create a new branch for your feature or bug fix:
    ```bash
    git checkout -b feature-name
    ```
3. Commit your changes:
    ```bash
    git commit -m "Add new feature"
    ```
4. Push the changes to your forked repository:
    ```bash
    git push origin feature-name
    ```
5. Submit a pull request and describe your changes.

---

### License

This project is licensed under the [MIT License](LICENSE).

---

### Contact

For any questions or support, please reach out to:

- **Project Maintainer**: [Sai Venkat Athmakur]
- **Email**: saivenkatathmakur7@gmail.com

---

### Key structure for Java

1. **Backend**: Replaced Node.js/Django with **Spring Boot**.
2. **Frontend**: Added options for **JSP/Thymeleaf** (traditional Java templates) and **React.js** (modern UI).
3. **Build Tools**: Maven or Gradle instead of npm/yarn.
4. **Database**: PostgreSQL/MySQL setup with Spring Data JPA.
5. **Export Tools**: Use **Apache POI** for Excel and **iText** for PDF generation.
6. **Deployment**: Instructions for running a Java Spring Boot application.

