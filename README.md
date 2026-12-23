![University Database Management System • Node.js, Express, MySQL and JavaScript](assets/cover.svg)

**How does a grade become part of a transcript?** Follow a student from course enrollment to a grade update, then see how MySQL assembles their academic record.

[Explore the screens](#explore-the-screens) · [Data model](#data-model) · [Run locally](#run-locally) · [API reference](#api-reference)

## Explore the screens

| Screen | What to try |
| --- | --- |
| [Dashboard](index.html) | Compare enrollment totals with the number of students and explore the GPA ranking. |
| [Students](students.html) | Find a student and note their ID. |
| [Courses](courses.html) | Explore the course catalog. |
| [Transcript](transcript.html) | Look up `24P-0001` after importing the sample records. |

![Transcript lookup from student ID through Express to the MySQL transcript view](assets/flow.svg)

The [Express server](server.js) passes the student ID to a parameterized query against `vw_student_transcript`. Enrollment and grade changes take a different path through stored procedures.

## Data model

[![University database entity relationship diagram](University-Database_Enhanced.png)](University-Database_Enhanced.png)

[Editable diagram](University_Database.drawio) · [Sample queries](University-Databse-Queries.sql)

| Database objects | Role |
| --- | --- |
| [12 tables](University_Database.sql) | A course can have several sections. Each enrollment links a student to one section. |
| [6 views](University-Database-View.sql) | Provide transcripts, schedules, department rosters, majors, benefits and course enrollment summaries. |
| [4 procedures and 3 triggers](University-Database-Procedures.sql) | Handle operations such as enrollment and grade changes, including a capacity check before enrollment. |

## Run locally

Use Node.js, npm, MySQL 8 and a Bash shell. **Use a fresh local database.** The schema drops existing tables. The commands skip two non-MySQL shell directives at the beginning of the schema file.

```bash
git clone https://github.com/ik8800181-star/university-database.git
cd university-database
db=university-database-management
mysql -u root -p -e 'CREATE DATABASE `university-database-management`;' &&
sed '/^\./d' University_Database.sql | mysql -u root -p "$db" &&
mysql -u root -p "$db" < University-Database-DataSet.sql &&
mysql -u root -p "$db" < University-Database-View.sql &&
mysql -u root -p "$db" < University-Database-Procedures.sql
```

Check the connection settings in `server.js` against your local MySQL instance. Keep credentials out of commits.

```bash
npm install --no-save express mysql2 cors
node server.js
```

Open [index.html](index.html) from the cloned folder in your browser. The frontend calls the API on port 3000. To check the API separately, run this in a second terminal.

```bash
curl http://localhost:3000/api/transcript/24P-0001
```

## API reference

All routes start with `/api`. Use JSON bodies for writes.

| Method | Path | Input or result |
| --- | --- | --- |
| GET | `/students`, `/courses`, `/departments` | Academic directories |
| GET | `/enrollments`, `/schedule` | Registrations and section times |
| GET | `/instructors`, `/employees` | Staff records |
| GET | `/transcript/:student_id` | One student's transcript |
| POST | `/enroll` | `student_id`, `section_id`, `enrollment_date` |
| PUT | `/grade` | `student_id`, `section_id`, `grade` |

Keep this academic demo local. The API exposes student and staff data without sign-in.

---

**FAST–NUCES · Database Systems Lab · Spring 2025 · Group 13**  
Muhammad Ibrahim Khatak and Malik Muhammad Sanaullah  
Theory instructor — Shoaib Khan · Lab instructor — Muhammad Mehdi
