
# Priorify Hub

**A priority-first task manager for Android**

Priorify Hub is an Android app that helps students and employees keep track of tasks, due dates, and priorities. Users can add tasks, organize them by priority, and view upcoming tasks on a calendar. It is like a to-do list that eliminates the clutter of scattered notes, lists, and reminders by keeping tasks organized in one place. The app provides a simple way to keep track of responsibilities and focus on what needs to be completed first.

## Features

- Add tasks with a selected due date.
- Assign each task a High, Medium, or Low priority.
- View tasks grouped into color-coded priority sections.
- Mark tasks as complete using a checkbox.
- View tasks due on a selected date using the calendar.
- Save tasks on the device so they remain available after closing and reopening the app.

## Project Overview


### Target Users

- **Students:** Students balancing assignments, exams, projects, and other school responsibilities. Priorify Hub helps them organize tasks by priority and keep track of upcoming due dates.
- **Employees:** Employees managing multiple work responsibilities, projects, and deadlines. The app provides a simple way to organize daily tasks and keep track of what needs to be completed first.

### Problem Addressed

People often use the Notes app on their phones to write down tasks, reminders, and deadlines. However, these notes can become cluttered, making it difficult to organize responsibilities, identify important tasks, and keep track of due dates.

Priorify Hub addresses this problem by providing a dedicated place to manage tasks. Users can organize tasks by High, Medium, or Low priority, assign due dates, and view upcoming tasks on a calendar. This makes it easier to keep tasks organized and identify what needs attention first.

### Platform and Development Tools

- Operating System: Android
- Development Environment: Android Studio
- Project Template: Empty Views Activity
- Programming Language: Java
- Layouts: XML
- Wireframing Tool: Justinmind

## Data Storage

Priorify Hub uses SharedPreferences with JSON to save tasks locally on the device.

Each task contains:
- ID
- Task name
- Priority
- Due date
- Completed status

The app does not require a server or cloud storage. Completed tasks remain saved on the device but are no longer displayed in the active task list or calendar.

## Design and Wireframes

Wireframes for the main screen and calendar screen were created on November 11, 2026. The initial designs included hand-drawn sketches and digital wireframes created using Justinmind.

The final app was simplified from the original design. The settings menu was removed so development could focus on the main task management features.

### Hand-Drawn Wireframes

These sketches show the original layout ideas for the main screen and calendar screen.

<img width="200" alt="Hand-drawn wireframe 1" src="https://github.com/user-attachments/assets/b7dd6316-9fe6-4a92-94eb-c9562778234c" />

### Justinmind Wireframes

These digital wireframes show the planned app layout before development.

<img width="200" alt="Justinmind wirframe 2" src="https://github.com/user-attachments/assets/7ae9ee41-bedd-4d97-9596-610c6c4f20db" />
<img width="200" alt="Justinmind wireframe 1" src="https://github.com/user-attachments/assets/14f68cd2-8f0d-43e1-88fd-4f1f5d11a44c" />

### Final App Screenshots

The following screenshots show the completed Priorify Hub app, including the main task screen and calendar screen.

<img width="140" alt="Priorify Hub main screen" src="https://github.com/user-attachments/assets/14cef75c-762d-4734-9dc1-b2a206e91d05" />
<img width="140" alt="Priorify Hub calendar screen" src="https://github.com/user-attachments/assets/4feb58be-e6dd-4cb1-8faa-8eadc7f5b33e" />

## Front-End and Back-End Support

**Front End:** Priorify Hub uses XML layouts to define the appearance of the app screens. Java activities handle user interactions, including adding tasks, selecting priorities, choosing due dates, and viewing tasks on the calendar.

**Back End:** The app uses SharedPreferences with JSON to store task information locally on the device. No external server or cloud database is used. The `TaskStorage.java` class handles saving and retrieving task data.

## Development Timeline

- **v1.0 (October 2026):** Created the initial project outline.
- **v1.1 (November 11, 2026):** Completed the app design Wiki, hand-drawn and Justinmind wireframes, and finalized the app name, Priorify Hub.
- **v1.2 (November 22, 2026):** Changed the storage plan from SQLite to SharedPreferences with JSON to save tasks on the device.
- **v1.3 (December 1, 2026):** Reviewed the project outline and simplified the planned app features.
- **v1.4 (December 7, 2026):** Simplified the app design and developed the app using Java, including task priorities, due dates, task completion, and local data storage.
- **v1.5 (December 13, 2026):** Completed app testing, made final adjustments, and prepared the project for submission.

## Future Improvements

Future versions of Priorify Hub could include:

- **Settings menu:** Allow users to customize app preferences, such as default task priority and sorting order.
- **Completed tasks:** Add a separate section where users can review previously completed tasks.
- **Reminders:** Add notifications to remind users about upcoming due dates.
- **Cloud backup:** Allow users to back up and restore their tasks across devices.

## Project Structure
- MainActivity.java: Handles the main screen, adding tasks, and displaying tasks by priority.
- CalendarActivity.java: Displays tasks on the calendar based on their due dates.
- TaskStorage.java: Saves and retrieves tasks using SharedPreferences and JSON.
- AndroidManifest.xml: Contains the app configuration and activity declarations.
- Layout files: Define the appearance of the main screen and calendar screen.
- Drawable files: Provide the calendar icon and rounded button backgrounds.
- Values files: Store app colors, text strings, and themes.
- Mipmap folders: Contain the app launcher icons in different screen densities.
- XML files: Contain Android backup and data extraction rules.

## Portfolio

- App Name: Priorify Hub
- APK: https://drive.google.com/file/d/1DHMKrkeLGcOqhEqlLwR33jyOGtWwBAWf/view?usp=sharing
- Project ZIP: Available in the code section.
- QR Code:

  <img width="125" height="125" alt="qr-code" src="https://github.com/user-attachments/assets/1eb987f2-8960-41c4-8ba6-c2147f8695c5" />


## GitHub Link

- [Project Wiki](https://github.com/bal4abi/Android-App-Development-Project-/wiki)

