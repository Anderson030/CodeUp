EduTrack — Mini README for Diagrams

This repo includes two PlantUML diagrams to quickly understand the system’s architecture and data model.

<img width="1520" height="981" alt="CLASS" src="https://github.com/user-attachments/assets/e6ba1745-5a44-4293-89e1-cb618c4b993b" />
<img width="692" height="382" alt="DER" src="https://github.com/user-attachments/assets/a622d15c-3045-4f66-a3b3-031ba3a54cf6" />



1) Class Diagram (UML)

Purpose: Show code structure and dependencies between layers.

Includes:

Domain: Student, Course, Enrollment.
DTOs: StudentDTO, CourseDTO mapping to entities.
Application layer: StudentService, CourseService interfaces.
Infrastructure: StudentServiceImpl, CourseServiceImpl.
Web: StudentController, CourseController.
Repositories: JPA repositories linked to entities.

How to read: Controllers → Services → Repositories → Entities.
DTOs are used to expose/receive data without coupling controllers to entities.

2) ER Diagram (Database)

Purpose: Describe the logical database model.

Tables: Student, Course, Enrollment.

Relationships:

Student 1 — N Enrollment
Course 1 — N Enrollment
Unique constraint (student_id, course_id) prevents duplicate enrollments.
Key fields: PK id on each table; FKs student_id, course_id on Enrollment.
Suggested types and constraints (NOT NULL, UNIQUE, DEFAULT) are annotated.
Rendering the .puml files
Use the PlantUML plugin (IntelliJ/VS Code) or any online PlantUML server.

Suggested paths:

docs/uml/class-diagram.puml
docs/uml/er-diagram.puml

These diagrams match the minimal project scope (Students, Courses, Enrollments). Update them as you add new entities or use cases to keep architecture and database in sync.

Anderson Estudiar Blandón Alvarez

