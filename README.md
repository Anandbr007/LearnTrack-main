# LearnTrack

## Features

| Area | What you can do |
|------|-----------------|
| Students | Add, view all, search by ID, update, deactivate / reactivate |
| Courses | Add, view all, activate / deactivate |
| Enrollments | Enroll a student, view a student's enrollments, view all, mark COMPLETED or CANCELLED |
| Extras | Load sample data, inheritance / polymorphism demo |

Business rules enforced by the services:

- Inactive students or inactive courses cannot be enrolled.
- A student cannot have two ACTIVE enrollments in the same course.
- Only ACTIVE enrollments can be marked COMPLETED or CANCELLED.
- Invalid input (bad menu option, text instead of a number, unknown ID, invalid email) shows a
  friendly message instead of crashing.

## Project structure

```
learntrack/
├── README.md
├── docs/
│   ├── Setup_Instructions.md
│   ├── JVM_Basics.md
│   └── Design_Notes.md
└── src/com/airtribe/learntrack/
    ├── entity/      Person, Student, Trainer, Course, Enrollment, EnrollmentStatus
    ├── service/     StudentService, CourseService, EnrollmentService
    ├── ui/          Main (menu-driven console UI)
    ├── exception/   EntityNotFoundException, InvalidInputException
    └── util/        IdGenerator, InputValidator
```

# Setup Instructions

## JDK Version Used

JDK Version: 17.0.14

### Verify Installation

```bash
java -version
javac -version

**IDE (IntelliJ / Eclipse / VS Code):** open the `LearnTrack-main` folder, mark `src` as the sources
root, and run `com.airtribe.learntrack.ui.Main`.