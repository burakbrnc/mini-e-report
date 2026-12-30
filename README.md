# Mini E-Report

A small web app for doctors to keep patient records. You create an account, log in, and add patients to a list.

This is my first project(uploaded because of nostalgia). I built it with [Elif](https://github.com/elif-sen) in the summer of 2022, during my first year at university. It started out as `report` and `miniereport`; this repo is the version we actually finished building on.

![Patient list](docs/patients.jpg)

## What it does

- Sign up and log in with a username and password
- List all patients in a table
- Add a patient: name, national ID number, date of birth, phone, job, gender, report date, address
- Delete a patient
- Open a patient in an edit form (saving doesn't work yet, see below)

There is also a draft medical report page at `/report.jsp`. It only shows placeholder text and isn't connected to the patient records.

![Login page](docs/login.jpg)

## Built with

Java 8, Servlets and JSP, PostgreSQL (plain JDBC), Maven, and a bit of Bootstrap.

## Running it

You need a JDK (21 works), PostgreSQL, and **Tomcat 9**. Tomcat 10 and later won't work, because the code uses the old `javax.servlet` packages.

1. As a PostgreSQL admin, create the user and database the app expects (port 5432):

   ```sql
   CREATE USER test WITH PASSWORD 'test';
   CREATE DATABASE idpw OWNER test;
   ```

2. Connect to `idpw` as `test` and create the tables, plus a first login:

   ```sql
   CREATE TABLE idpw (
     user_id  SERIAL PRIMARY KEY,
     username VARCHAR(100),
     password VARCHAR(100)
   );

   CREATE TABLE patients (
     patient_id    SERIAL PRIMARY KEY,
     first_name    VARCHAR(100),
     last_name     VARCHAR(100),
     tc_no         BIGINT,
     date_of_birth DATE,
     tel_no        BIGINT,
     job           VARCHAR(100),
     gender        VARCHAR(20),
     report_date   DATE,
     address       VARCHAR(255)
   );

   INSERT INTO idpw (username, password) VALUES ('test', 'test');
   ```

3. Build it:

   ```bash
   sh ./mvnw clean package
   ```

4. Copy `target/demo2-1.0-SNAPSHOT.war` into Tomcat's `webapps` folder as `demo2_war_exploded.war`. The name matters because the Log Out link points to it.

5. Start Tomcat, open <http://localhost:8080/demo2_war_exploded/> and log in with `test` / `test`.

If the server shuts down as soon as you try to log in, it couldn't reach the database.

## Known problems

- Saving an edited patient fails: the update query never gets the patient's ID.
- Turkish letters such as ş and ü get garbled when a patient is saved.
- The "Patient" link in the top bar leads to a 404.
- Passwords are stored as plain text, and the patient pages can be opened without logging in.

It's an old first project, so expect rough edges, and please don't put real patient data in it.
