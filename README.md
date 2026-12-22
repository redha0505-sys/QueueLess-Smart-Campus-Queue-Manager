# QueueLess — Smart Campus Queue Manager

A responsive campus queue management frontend prototype developed as a college mini-project for SRM Institute of Science and Technology, Ramapuram. It demonstrates digital token booking and service counter workflows through student and staff dashboards.

## Features

- Student and staff dashboard switching.
- Digital token booking and cancellation.
- Campus service categories: college office, accounts and fees, canteen and library.
- Queue status, estimated waiting time and student booking history.
- Staff controls to call, complete or skip tokens.
- Printable token slips, voice announcements and a simulated queue progression.
- Browser localStorage persistence, responsive styling and dark mode.

## Technology stack

HTML5, CSS, Tailwind CSS (CDN), JavaScript, localStorage, Font Awesome, Google Fonts and browser speech synthesis.

## Run locally

Open `index.html` in a modern browser. An internet connection is recommended because styling, fonts and icons are loaded via public CDNs. Voice announcements depend on browser support and permissions.

## Deployment

1. Create a public GitHub repository called `QueueLess-Smart-Campus-Queue-Manager`.
2. Extract the ZIP and upload its contents to the repository root.
3. Commit the files to the main branch.
4. Enable GitHub Pages under Settings > Pages, deploy from the main branch and root folder.
5. Visit the published URL shown in Pages settings.

## Project scope

This is the single-file browser-based prototype of the QueueLess concept, not a production campus service or a shared database-backed system. Student/staff switching is a demonstration, not authentication. Queue state is stored on the current browser and is not synchronized between devices. All built-in student names and IDs are fictional placeholders; do not enter real student identifiers or sensitive data. Demo tokens are not valid campus passes. The original design and queue logic are preserved; demo labels and anonymized seed data were added, notes are escaped when rendered, and storage keys are namespaced for this public version.

## Manual testing

- Open Student View, book a token and check status and history.
- Switch to Staff View and call, complete or skip a token.
- Return to Student View and check the state.
- Reload and confirm local storage persists the queue.
- Test dark mode, voice announcement, print preview and mobile layout.

This repository showcases a college academic prototype, not an official SRM application.

Author: Redha M S. Add any original project team members as appropriate.
