# CityCare Hospital Appointment System

A Java-based hospital appointment management web application built with **JSP**, **Jakarta Servlets**, **MySQL**, and **Maven**. It provides patient-facing appointment workflows and administrative tools for managing doctors, appointments, and staff.

## Features

- Patient registration, login, and dashboard.
- Doctor listing and appointment booking.
- Appointment status management and availability checks.
- Administrative dashboard, staff management, and appointment reports.
- Password-reset workflow.
- AI-assisted department guidance through a Groq chat-completions endpoint.
- Email utility for application notifications.

## Technology stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Web layer | JSP, Jakarta Servlet 6.1 |
| Build | Maven, WAR packaging |
| Database | MySQL 8.x Connector/J |
| JSON | Gson |
| AI integration | Groq API |
| Runtime | Apache Tomcat 10.1 |

## Architecture

```text
Browser
  |
  v
JSP pages (src/main/webapp)
  |
  v
Jakarta Servlets (src/main/java/com/hospital/web)
  |
  v
DAO layer (src/main/java/com/hospital/dao)
  |
  v
MySQL database
```

- **Web layer:** JSP pages render login, registration, patient, appointment, and admin screens.
- **Servlet layer:** Handles HTTP requests and coordinates application operations.
- **DAO layer:** Uses JDBC and prepared statements to read and write users, doctors, and appointments.
- **Model/utilities:** Holds application models, password utility, and email utility.

## Prerequisites

- JDK 17
- Apache Maven 3.8+
- MySQL 8.x
- Apache Tomcat 10.1
- A Groq API key (only required for the AI assistant)

## Database configuration

The application reads its database connection from environment variables:

| Variable | Description |
|---|---|
| `DB_URL` | JDBC URL for the MySQL database |
| `DB_USER` | MySQL username |
| `DB_PASSWORD` | MySQL password |
| `GROQ_API_KEY` | API key used by the AI chat servlet |

Create a MySQL database and configure the tables expected by the DAO layer: `users`, `doctors`, `departments`, and `appointments`. The repository currently does not include a database schema or seed-data SQL file, so the database must be initialized separately before running the application.

Example JDBC URL (adjust host, port, and database name to your setup):

```text
jdbc:mysql://localhost:3306/hospital_db
```

Set the variables in your shell or deployment environment. Do not commit real credentials or API keys.

## Build

From the repository root:

```bash
./mvnw clean package
```

On Windows PowerShell:

```powershell
.\mvnw.cmd clean package
```

The deployable WAR is generated under `target/`.

## Run on Tomcat

1. Build the project.
2. Copy the generated WAR into Tomcat's `webapps` directory.
3. Start Tomcat.
4. Open the deployed application in your browser and navigate to `/login.jsp`.

The included Dockerfile builds the WAR with Maven and deploys it to Tomcat as the root application on port **8080**.

## Testing

Run the Maven test lifecycle:

```bash
./mvnw test
```

Automated test coverage is currently limited; verify database connectivity, registration/login, appointment booking, status updates, and the AI endpoint in a configured local environment.

## Security notes

This repository is an educational/demo project and should receive a security review before production use. In particular, the current password utility uses unsalted SHA-256 rather than a password-specific hashing algorithm such as Argon2id or bcrypt. The AI endpoint also depends on an externally supplied API key. Keep secrets outside source control and restrict access to the deployed service.

## License

No license file is currently included. Contact the repository owner before reusing or redistributing this project.
