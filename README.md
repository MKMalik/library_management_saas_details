# library_management_saas_details

## Overview:
A mobile-first SaaS platform for self-study libraries, built to solve real-world problems like manual attendance, fee tracking, and member engagement. Validated by running a real 20-seat library for deep operational insight.

## Tech Stack:
Node.js, Express, MySQL, Flutter (Admin + Member), Docker, Bash scripting, Local Notifications

## Projects & Achievements:
- Built a multi-vendor backend with role-based access, supporting seat allocation, attendance, fees, analytics, and holiday tracking.
- Developed two production-ready Flutter apps:
  - Admin App: Seat & fee management, holiday scheduling, badge creation, streak freeze logic
  - Member App: Entry via WiFi BSSID, streak tracking, badge showcase, fee reminders
- Designed a custom badge system:

  - Admins can define badges with custom titles, descriptions, and criteria (join-date days, total entry days, etc.)
  - Badges are auto-awarded when thresholds are met
- Introduced streak freeze points, earned by on-time fee payment — members can use freeze points to preserve streaks during valid absences.
- Addressed core pain points of library owners:

  - Missed fee follow-ups
  - No insights on member engagement or activity
- Designed and operated on a bare-metal home server, fully self-hosted with Docker, MySQL, and bash-scripted automation for logs, backups, and uptime — achieving near-zero infrastructure cost
- After TableTop.co.in, chose to build and operate a real 20-seat library to validate assumptions, test usability in the field, and align features with true admin needs.
- Currently supports active members across multiple centers with increasing adoption and strong feedback loops.
