# Bowling Performance & Arsenal Manager
## Software Requirements Specification — Version 1.0

**Project Type:** Personal Software Project  
**Language:** Python  
**Initial Interface:** Command-line (CLI)  
**Architecture:** Object-oriented  
**Data Storage:** JSON  
**Users:** Single user  
**Status:** Planned

---

## 1. Project Overview

The Bowling Performance & Arsenal Manager is a Python application designed to help a bowler manage their bowling equipment, record bowling sessions, maintain equipment maintenance records, and analyze personal bowling performance.

The initial release will be a command-line application with persistent JSON storage.

The application will be designed using modular, object-oriented programming principles to support future expansion into a database-backed web application.

## 2. Project Objectives

The primary objectives are:

1. Maintain a digital inventory of bowling equipment.
2. Store detailed technical specifications for each bowling ball.
3. Record bowling sessions and individual game scores.
4. Associate bowling balls with individual games.
5. Maintain a history of bowling ball maintenance.
6. Calculate basic bowling performance statistics.
7. Persist application data between executions.
8. Establish a modular codebase that supports future development.

## 3. Functional Requirements

### 3.1 Bowling Arsenal Management

The application shall allow the user to:

- Add a bowling ball.
- View all bowling balls.
- View individual bowling ball details.
- Edit existing bowling ball information.
- Delete a bowling ball.
- Search for bowling balls by name or manufacturer.

Each bowling ball should support the following information:

| Field | Description |
|---|---|
| ID | Unique identifier |
| Manufacturer | Bowling ball manufacturer |
| Model | Ball model |
| Name | User-assigned name (optional) |
| Coverstock | Solid, Pearl, Hybrid, Urethane, etc. |
| Coverstock name | Specific coverstock designation |
| Core | Core name or description |
| RG | Radius of Gyration |
| Differential | Total differential |
| Intermediate differential | Optional differential |
| Weight | Ball weight |
| Layout | Drilling layout |
| Pin-to-PAP | Pin-to-PAP measurement |
| Surface | Current surface preparation |
| Purchase date | Date acquired |
| Notes | Additional information |

All technical measurements should be optional where the user does not have the information.

### 3.2 Bowling Session Management

The application shall allow the user to:

- Create a bowling session.
- View recorded sessions.
- View individual session details.
- Edit session information.
- Delete sessions.
- Record multiple games within a session.

Each session should support:

- Unique session ID.
- Date.
- Bowling center.
- Session type (Practice, League, Tournament).
- Oil pattern (optional).
- Lane surface (optional).
- Lane number or pair (optional).
- Notes.

Each game should support:

- Unique game ID.
- Game number within the session.
- Score.
- Bowling ball used.
- Optional notes.

A bowling ball must reference an existing ball in the arsenal. The application should also preserve historical session records if a ball is subsequently removed from the active arsenal.

### 3.3 Equipment Maintenance

The application shall allow the user to:

- Record maintenance performed on a bowling ball.
- View maintenance history.
- Record surface changes.
- Record maintenance dates and notes.

Maintenance records should support:

- Maintenance ID.
- Bowling ball ID.
- Date.
- Maintenance type.
- Previous surface.
- New surface.
- Notes.

Examples include resurfacing, detoxification, cleaning, and other maintenance activities.

### 3.4 Performance Analytics

The application shall calculate:

- Total games recorded.
- Total pins.
- Overall bowling average.
- High game.
- High series.
- Average by bowling center.
- Average by session type.

Statistics shall be calculated from stored game records rather than manually entered values.

A session series shall be calculated from the individual games recorded in that session.

## 4. Data Storage Requirements

Version 1.0 shall use JSON files for persistent storage.

Proposed storage files:

- `bowling_balls.json`
- `bowling_sessions.json`
- `maintenance_records.json`

Requirements:

- Data must persist after application shutdown.
- The application must handle missing data files.
- Invalid or corrupted JSON must produce a useful error message.
- Unique identifiers must be assigned to records.
- Data must be validated before saving.

## 5. User Interface Requirements

Version 1.0 shall provide a text-based menu.

Proposed main menu:

1. Manage Bowling Arsenal
2. Manage Bowling Sessions
3. Manage Equipment Maintenance
4. View Performance Statistics
5. Exit

Each section shall provide its own submenu.

The application shall:

- Validate user input.
- Handle invalid menu selections.
- Provide meaningful error messages.
- Confirm destructive actions such as deletion.
- Display clear summaries after successful operations.

## 6. Non-Functional Requirements

- Written entirely in Python.
- Use object-oriented programming where appropriate.
- Organize functionality into separate modules.
- Avoid unnecessary third-party dependencies.
- Follow readable Python naming conventions.
- Include appropriate error handling.
- Include automated tests.
- Maintain version control using Git.
- Document installation and usage in README.md.

## 7. Version 1.0 Exclusions

The following features are explicitly outside the initial release:

- Frame-by-frame scoring.
- Automatic score recognition.
- Lane oil pattern visualization.
- Advanced ball recommendation algorithms.
- Web-based graphical interface.
- Multi-user support.
- Cloud synchronization.
- External API integrations.
- Automatic performance predictions.

These features may be considered for future versions.

## 8. Future Development Roadmap

| Version | Planned additions |
|---|---|
| 1.0 | Python CLI, JSON storage, arsenal, sessions, statistics |
| 1.1 | Improved reports and search functionality |
| 2.0 | SQLite database integration |
| 2.1 | Expanded automated testing |
| 3.0 | Web interface using Flask or FastAPI |
| 3.1 | Interactive statistics dashboard |
| 4.0 | Docker containerization |
| 4.1 | GitHub Actions CI/CD |
| 5.0 | Linux server deployment and monitoring |
| 6.0 | Advanced analytics and oil pattern analysis |

## 9. Initial Definition of Done

Version 1.0 shall be considered complete when:

- Bowling balls can be created, viewed, edited, and deleted.
- Bowling sessions can be created and viewed.
- Individual games can be recorded.
- Games can be associated with bowling balls.
- Maintenance records can be created and retrieved.
- Performance statistics calculate correctly.
- Data persists between application executions.
- Invalid input is handled gracefully.
- Automated tests cover core functionality.
- Project documentation is available.

---

**End of Requirements Specification**
