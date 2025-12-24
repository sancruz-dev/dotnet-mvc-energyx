# EnergyX

## Project Definition
EnergyX is a web application developed to optimize the management of industrial shifts and reactors, enabling efficient data monitoring, report organization, and secure access control for operators. The project aims to solve management difficulties in industrial environments by centralizing critical information in an intuitive and functional interface.

Through API consumption and a robust backend developed in .NET, EnergyX delivers a system capable of ensuring security, performance, and scalability.

---

## *Scope*

### *Current Scope*
So far, the project includes:
- Operator registration and authentication.
- Secure session control (based on the logged-in operator).
- Detailed queries about shifts and reactors.
- Reports generated based on stored data.
- Implementation of business rules with strict validations.

### *Future Scope*
- Consumption of external APIs for integration with other industrial systems.
- Implementation of real-time reactor monitoring.
- Improvements to the graphical interface with dynamic dashboards.
- Granular permission control for operators.

---

## *Functional Requirements*
1. *Operator Registration*: Allow the registration of operators with basic information and credentials.
2. *Authentication*: Validate operators through secure login.
3. *Reactor Management*: Register, query, and update reactor information.
4. *Shift Reports*: Generate and view reports based on operational data.
5. *Session Control*: Ensure access to functionalities only for authenticated users.

---

## *Non-Functional Requirements*
1. *Scalability*: The architecture must allow system expansion as industrial demands grow.
2. *Security*: Protection of sensitive data, robust authentication, and session control.
3. *Performance*: Efficient response to requests, even with large volumes of data.
4. *Documentation*: Clear, well-documented code and Swagger support for endpoints.

---

### *Presentation Layer:*
- Implementation of responsive layouts using Bootstrap 5.
- Creation of custom routes for operations such as login and operator management.
- Development of front-end validations to improve usability.
- Display of dynamic error or success messages (using ViewModels).

### *Controller Layer:*
- Refactoring of controllers for better alignment with business rules.
- Session-based access control, restricting functionalities to logged-in operators.
- Secure redirects and efficient error handling.

### *Data Layer:*
- Adjustments to entity mapping using Entity Framework Core.
- Implementation of new optimized queries for shift reports.
- Oracle database configuration for greater stability in industrial scenarios.

---

## *Technologies Used*

### *Backend*
- *ASP.NET Core 8.0*: Main framework for building the system.
- *Entity Framework Core*: ORM for database interaction.
- *Oracle Database*: Database for secure and scalable storage.
- *AutoMapper*: Object mapping to simplify data transformation operations.

### *Frontend*
- *Bootstrap 5*: CSS framework for building responsive layouts.
- *JavaScript*: For dynamic functionalities and validations.
- *HTML/CSS*: Building custom interfaces.

---

## *How to Run the Project*

1. Clone the repository to your local machine:
   ```bash
   git clone https://github.com/sancruz-dev/dotnet-mvc-energyx.git

2. Open the project.
3. In developer powerShell, type the commando: 'dotnet watch run'.

