# Gamitama
Gamitama is a gamified work-tracking platform developed as part of a master's thesis research project at Charles University in Prague.

About
This platform was built to support an experimental study examining the effects of gamification on motivation, productivity, and mental well-being among remote and hybrid workers.
Participants used the platform over a two-week period to log their daily work behaviours. The study employed a two-group experimental design — a gamified group and a control group.

Gamified Group — Gamitama
The gamified version of the platform featured a dark, game-inspired interface including:
Experience points (XP) awarded for each logged behaviour
Four progressive levels based on XP accumulated
Five unlockable badges for specific achievements
A daily streak tracker
A leaderboard showing XP rankings among participants

Control Group — Daily Work Log
The control group used a functionally identical platform with the same daily check-in behaviours and logging structure, but with no gamification elements — no XP, no levels, no badges, no leaderboard, and a neutral visual design.

Both groups logged the same five categories of work behaviour each day:
Planning — listing key tasks for the day
Focus — completing uninterrupted focus blocks (25–50 min)
Task completion — marking planned tasks as done
Communication — sending helpful updates or feedback to colleagues
Reflection — end-of-day reflection or scheduling a break

Thesis
TitleGamification and its Impact on Motivation and Mental Wellbeing in Flexible Work EnvironmentsAuthorEma P. InstitutionCharles University, Faculty of Arts Year2026 
Technical Information
The platform is built as a single HTML file with embedded CSS and JavaScript. No frameworks or build tools are required. It connects to a Supabase backend for storing participant login codes, group assignments, and daily log entries.

Stack:
HTML5, CSS3, vanilla JavaScript
Supabase — database and REST API
Google Fonts — DM Sans, DM Serif Display, Bitcount Prop Double

Database tables used:
participants — stores participant codes and group assignment (gamified or control)
logs — stores daily check-in entries per participant, including date, XP earned, and individual behaviour checkboxes

How to Run
⚠️ Note: This file requires a configured Supabase database with the appropriate table structure to function. The credentials have been removed for publication. The code is provided for transparency and documentation purposes as part of the thesis research.

If you wish to run the platform yourself:

Create a free project at supabase.com
Create the following tables in your Supabase database:
Table: participants
ColumnTypecodetext (primary key)group_nametext (gamified or control)
Table: logs
ColumnTypecodetextdatedatexpintegerb1booleanb2abooleanb2bbooleanb2cbooleanb2dbooleanb3abooleanb3bbooleanb3cbooleanb3dbooleanb3ebooleanb4abooleanb4bbooleanb5boolean

Open gamitama_final.html in a text editor and replace the placeholder values:

javascriptconst SUPABASE_URL = "YOUR_SUPABASE_URL";
const SUPABASE_KEY = "YOUR_SUPABASE_ANON_KEY";
const ADMIN_PASS  = "YOUR_ADMIN_PASSWORD";

Open the file in any modern web browser — no server or installation required.

Privacy & Ethics
This platform was used in an academic study conducted in accordance with the ethical guidelines of Charles University. Participant data collected during the study has been anonymised and is not included in this repository. The Supabase credentials used during the live study have been removed from this code prior to publication.
