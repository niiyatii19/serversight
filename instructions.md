# ServerSight

## Project Title

ServerSight: A Game Server Status and Health Monitoring Website



## Context

ServerSight is a web platform built for gamers, esports organizers, and game studio operations teams who need to check whether a game server is currently online, under maintenance, or experiencing an outage. The platform shows server status, scheduled maintenance windows with countdown timers, regional latency data, and downtime history for six major online games in one place.

This task covers a complete frontend-only web application delivered as a folder containing the full source code. The application runs in a desktop web browser. No backend, database, or live API integration is required. All data displayed on the platform uses static mock data.



## Project Information

| Field             | Details                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------- |
| Project Type      | Frontend Web Application                                                                    |
| Platform / Medium | Desktop Web Browser                                                                         |
| Deliverable Type  | Source code folder or public GitHub repository link                                         |
| Primary Goal      | Build a six-page server status monitoring website using static mock data and dark UI        |



## Project Background

Players who want to check whether a game is online currently have to visit multiple Discord servers, Reddit threads, or official social media accounts before they get a clear answer. ServerSight solves this by placing the status of six major online games on a single website. The platform shows live-looking status badges, scheduled maintenance countdowns, regional latency tables, and downtime history using static mock data so that the entire experience feels real without requiring any backend infrastructure.



## Project Overview

Build a six-page frontend web application named ServerSight. The website shows server status information for six games: BGMI, Valorant, CS2, Apex Legends, FIFA, and Fortnite. Each game has a status badge that shows one of three values: Online, Maintenance, or Outage. The website includes a dashboard, a game detail page template, an incident listing page, a maintenance listing page, a landing page, and an about and contact page. All data on every page uses static mock data. The application uses a dark color theme throughout.



## Platform Details

The application is a static frontend build. All status values, countdown timers, latency figures, incident records, maintenance windows, and uptime percentages are hardcoded as static mock data. No API calls are made to any external service. The application must display correctly on desktop screen sizes. Mobile responsiveness is required but mobile-specific optimization is out of scope.



## Main Goal

Deliver a complete six-page frontend web application that a visitor can open in a browser and immediately understand the server status of all six supported games. The application must include all pages and features listed below.

1. Landing page with six game status cards
2. Dashboard with status cards, maintenance panel, and recent incident feed
3. Game detail page template with regional status table, downtime history table, and uptime percentage
4. Incident page listing all recorded incidents
5. Maintenance page listing all scheduled and past maintenance windows
6. About and contact page with a contact form



## Reference Assets

The following files are provided for this task. All files are located in the data folder.

| # | Asset | File Name | Notes |
|---|---|---|---|
| 1 | Dashboard wireframe | `dashboard_wireframe.png` | Annotated wireframe showing the dashboard layout |
| 2 | Game detail wireframe | `game_detail_wireframe.png` | Annotated wireframe showing the game detail page layout |
| 3 | Color palette reference | `color_palette.png` | Dark theme color values used across the platform |
| 4 | Status badge reference | `status_badge_reference.png` | Shows the three status badge designs |



## Scope of Work

Build a six-page frontend web application using React with Next.js or React with Vite. Use Tailwind CSS for styling. Use Recharts or Chart.js for charts on the game detail page. All data is static mock data. Reference assets are provided for visual guidance only and do not need to be replicated exactly.

### In Scope

- Landing page with a headline, a short platform description, and a grid of six game cards
- Dashboard page with six game status cards, a scheduled maintenance panel, and a recent incident feed
- One reusable game detail page template populated with static mock data for each supported game
- Incident page listing all recorded incidents with severity, timestamps, and resolution status
- Maintenance page listing all scheduled and past maintenance windows
- About and contact page with a three-field contact form
- Sidebar navigation on the dashboard, game detail, incident, and maintenance pages containing exactly seven menu items
- Dark color theme applied across all six pages
- Fully responsive layout that displays correctly on mobile, tablet, and desktop screen sizes
- Static mock data for all status values, timers, latency figures, incident records, maintenance windows, and uptime percentages

### Out of Scope

- Live API integration with any game server
- User authentication or login system
- Backend server or database of any kind
- Payment or subscription features
- Mobile application
- Sound effects or animations beyond standard CSS transitions



## Requirements

The following requirements apply to the complete six-page frontend web application.

### Pages

| No | Requirement |
|---|---|
| 1 | The application must contain exactly six pages: Landing, Dashboard, Game Detail, Incident, Maintenance, and About and Contact. |
| 2 | The landing page must display a grid of six game cards, one for each supported game. |
| 3 | Each game card on the landing page must display the game name, a game icon, and one status badge. |
| 4 | The dashboard page must display six game status cards. |
| 5 | Each game status card on the dashboard must display the game name, one status badge, the last checked time, and a link to the game detail page. |
| 6 | The dashboard must display a scheduled maintenance panel containing upcoming maintenance entries. |
| 7 | Each maintenance entry in the scheduled maintenance panel must display the game name, start time, end time, affected region, and a countdown timer in HH:MM:SS format. |
| 8 | The dashboard must display a recent incident feed containing exactly five incident entries. |
| 9 | Each incident entry in the recent incident feed must display the timestamp, game name, incident type, and current state. |
| 10 | The game detail page must display one status badge for the game. |
| 11 | The game detail page must display a regional status table with exactly four rows: India, NA, EU, and Japan. |
| 12 | Each row in the regional status table must display the region name, a simulated latency value in milliseconds, and one status badge. |
| 13 | The game detail page must display a downtime history table with exactly seven rows, one for each of the past seven days. |
| 14 | Each row in the downtime history table must display the date, the duration of downtime in minutes, and the incident type. |
| 15 | The game detail page must display the uptime percentage for the past thirty days as a single number. |
| 16 | The game detail page must display a chart showing uptime data using static mock data. |
| 17 | The incident page must list at least six incident entries. |
| 18 | Each incident entry on the incident page must display the game name, incident title, severity level, start time, end time, and resolution status. |
| 19 | The maintenance page must list at least six maintenance window entries. |
| 20 | Each maintenance window entry on the maintenance page must display the game name, scheduled start time, scheduled end time, affected region, affected services, and current state. The current state value must be one of three values: Upcoming, In Progress, or Completed. |
| 21 | The about and contact page must contain an About section that describes the platform in three to five sentences. |
| 22 | The about and contact page must contain a contact form with exactly three fields: name, email address, and message. |
| 23 | The contact form must contain a submit button. The form does not need to send data anywhere. |

### Status Values

| No | Requirement |
|---|---|
| 24 | Every status badge across all six pages must use exactly one of three text values: Online, Maintenance, or Outage. |
| 25 | The Online status badge must use a green color. |
| 26 | The Maintenance status badge must use a yellow color. |
| 27 | The Outage status badge must use a red color. |

### Severity Values

| No | Requirement |
|---|---|
| 28 | Every incident entry across all pages must use exactly one of two severity values: Major or Minor. |

### Navigation

| No | Requirement |
|---|---|
| 29 | A sidebar navigation must be present on the Dashboard, Game Detail, Incident, and Maintenance pages. |
| 30 | The sidebar must contain exactly seven menu items. |

### UI and Responsiveness

| No | Requirement |
|---|---|
| 31 | The entire application must use a dark color theme on all six pages. |
| 32 | All six pages must display correctly on mobile, tablet, and desktop screen sizes. |

### Countdown Timer

| No | Requirement |
|---|---|
| 33 | Each maintenance entry in the scheduled maintenance panel must display a countdown timer. |
| 34 | The countdown timer must display in HH:MM:SS format. |
| 35 | The countdown timer must be based on static mock data. |

### Supported Games

| No | Requirement |
|---|---|
| 36 | The application must include data for exactly six games: BGMI, Valorant, CS2, Apex Legends, FIFA, and Fortnite. |



## Technical Specifications

- **Framework:** React with Next.js (preferred) or React with Vite
- **Styling:** Tailwind CSS
- **Charts:** Recharts or Chart.js
- **Data:** Static mock data only, no external API calls
- **Target Browser:** Desktop web browser

### Allowed

- React functional components and hooks
- Tailwind CSS utility classes
- Recharts or Chart.js for charts
- Hardcoded static mock data inside component files or a separate data file

### Not Allowed

- External API calls to any game server or third-party service
- Backend server, database, or persistent storage
- User authentication of any kind



## Developer's Choices

| Decision | Accepted Options |
|---|---|
| Framework | React with Next.js or React with Vite |
| Chart library | Recharts or Chart.js |
| Game icons | Simple colored squares, text labels, or free icon sets |
| Mock data format | Hardcoded in component files or in a separate data.js file |



## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | Complete source code | ZIP file or public GitHub repository link | All six pages implemented using static mock data |
| 2 | README file | README.md | Instructions for running the project locally |

### File Naming Convention

All delivered files must follow these rules:

- Lowercase with underscores
- No spaces
- No version numbers
- No alternate naming

### Folder Structure

```
serversight/
  README.md
  package.json
  src/
    pages/ or app/
    components/
    data/
```



## Scope Boundaries

### DO
- Build all six pages listed in the requirements
- Use static mock data for all status values, timers, latency figures, incident records, maintenance windows, and uptime percentages
- Use Tailwind CSS for all styling
- Apply the dark color theme across all six pages
- Include a README file with local setup instructions

### DO NOT
- Make any API calls to external game servers or third-party services
- Add a backend, database, or persistent storage
- Add user authentication or login functionality
- Add payment or subscription features
- Build a mobile application



## Quality Control / Pre-Submission Checklist

Before submitting, confirm all of the following:

1. [ ] All six pages are present and load without errors.
2. [ ] The sidebar navigation is present on the Dashboard, Game Detail, Incident, and Maintenance pages.
3. [ ] The sidebar contains exactly seven menu items.
4. [ ] All status badges use only the values Online, Maintenance, or Outage.
5. [ ] All incident entries use only the severity values Major or Minor.
6. [ ] The countdown timer on the maintenance panel displays in HH:MM:SS format.
7. [ ] The regional status table on the game detail page contains exactly four rows.
8. [ ] The downtime history table on the game detail page contains exactly seven rows.
9. [ ] The contact form contains exactly three fields: name, email address, and message.
10. [ ] All six supported games are present across all pages.
11. [ ] The README file contains instructions for running the project locally.
12. [ ] No external API calls are made.



## Future Scope

ServerSight may consider the following extensions after reviewing the deliverable. These are not part of the current task.

- Connecting the platform to live game server APIs for real-time status data
- Adding user accounts so players can subscribe to status alerts for specific games
- Building a mobile application version of the platform
- Adding a public API so third-party tools can pull ServerSight status data



## Acceptance Criteria

- All six pages are present and display correctly in a desktop web browser.
- The landing page displays a grid of six game cards, one for each supported game.
- Each game card displays the game name, a game icon, and one status badge.
- The dashboard displays six game status cards, a scheduled maintenance panel with upcoming maintenance entries, and a recent incident feed with exactly five entries.
- The game detail page displays a regional status table with exactly four rows, a downtime history table with exactly seven rows, and an uptime percentage for the past thirty days.
- The incident page lists at least six incident entries, each showing game name, incident title, severity level, start time, end time, and resolution status.
- The maintenance page lists at least six maintenance window entries, each showing game name, start time, end time, affected region, affected services, and current state.
- The about and contact page contains an About section with three to five sentences and a contact form with exactly three fields: name, email address, and message.
- All status badges use only the values Online, Maintenance, or Outage.
- All incident entries use only the severity values Major or Minor.
- The sidebar on the Dashboard, Game Detail, Incident, and Maintenance pages contains exactly seven menu items.
- The countdown timer on the maintenance panel displays in HH:MM:SS format.
- The entire application uses a dark color theme on all six pages.
- No external API calls are made to any game server or third-party service.
- A README file is included with instructions for running the project locally.



## File Names

- README.md
- package.json



## Final Deliverables Checklist

| # | File | Requirement |
|---|---|---|
| 1 | Source code | Inside serversight folder, all six pages implemented, no external API calls, opens in browser without errors |
| 2 | README.md | Inside serversight folder, contains local setup instructions |



## Final Goal

The completed deliverable is a six-page frontend web application that any visitor can open in a browser and immediately understand the server status of BGMI, Valorant, CS2, Apex Legends, FIFA, and Fortnite. The landing page shows all six games at a glance. The dashboard gives a full operational view with status cards, maintenance countdowns, and recent incidents. The game detail page gives a deep view of one game including regional status, downtime history, and uptime percentage. The incident and maintenance pages give historical records. The about and contact page gives platform information and a contact form. All data is static mock data. The dark theme applies across all six pages.
