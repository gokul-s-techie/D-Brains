# D-Brains

**D-Brains** is a Java web application for **database synchronisation and management**.
It keeps a *master* MySQL database and one or more *client* databases consistent, and bundles the day-to-day tools
needed to manage them (query helper, CSV/SQL bulk loading, MySQL ⇄ PostgreSQL command translation, server status control)
in a single browser UI.

## What is it and why is it useful?

Copying changes between databases by hand is slow and error prone. With D-Brains you register your servers once and
let the application take care of making the copies match:

* **Data harmonisation** - a change made on the master (new rows, updated rows, removed rows) is mirrored on every client,
  so reports, back-ups and read replicas always see the same data.
* **Distributed set-ups** - keep staging, test and remote-site databases in step with production without writing sync scripts.
* **One place to manage everything** - connect to servers, load files, run queries and check server health from one dashboard.

## Features

| Area | What it does |
| --- | --- |
| **DB-Sync** | Pick a master database and its clients and synchronise them with three modes: **Insert Sync**, **Update Sync** and **Drop Sync** (`Compare`, `DbUpdate`, `SyncCreate`, `Insertion`) |
| **Client management** | Register / remove client servers and the users used to reach them (`AddSqlClient`, `ClientRemove`, `Useradd`, `UserRemove`, `RemoteUser`) |
| **Bulk Load** | Insert data from **CSV** or **SQL** files into a database (`CsvConvert`, `CsvFileReader`, `SqlDumper`) |
| **Q-Creator** | Cheat-sheet of commands, data types and functions (DML, DDL, TCL, DCL) for MySQL and PostgreSQL, with a **MySQL → PostgreSQL translator** (`MysqlConvertor`) |
| **PostgreSQL support** | Browse PostgreSQL databases, tables and data (`Psqlshow`, `PsqlTable`, `PsqlTableData`, `PsqlCreate`) |
| **Server control** | Check the status of the MySQL / PostgreSQL service on a remote machine over SSH (`MysqlWork`, via JSch) |
| **Accounts** | Sign up / log in, activity log of the user (`Signpage`, `LogChecker`, `LogDetail`) |
| **Guides** | Built-in *User Guide*, *Documentation* and *Instructions* pages |

## How it works

```text
                ┌──────────────┐   1. register servers / users
   Browser ───► │  D-Brains    │ ───────────────────────────────┐
  (HTML/JS/CSS) │  servlets    │                                ▼
                └──────┬───────┘                       ┌─────────────────┐
                       │ JDBC                          │ D-Brains meta   │
                       │                               │ DBs (users,     │
        2. read master │          3. compare + apply   │ clients, logs)  │
                       ▼          ▼                    └─────────────────┘
                ┌────────────┐   ┌────────────┐   ┌────────────┐
                │ Master DB  │──►│ Client DB 1│   │ Client DB n│
                └────────────┘   └────────────┘   └────────────┘
```

1. Log in and add the **master** and **client** servers (IP address, user, password).
2. Choose the database / tables to keep in sync.
3. D-Brains compares the master with each client over JDBC and applies the missing inserts, updates and drops.

## Project layout

```text
.
├── index1.html, index.html, Mainwork.html …   front end pages (welcome page, dashboard, guides)
├── login.jsp, Signup.jsp                      log in / sign up
├── Base.js, *.css                             client side code and styles
├── main/java/SYNC/                            servlets (one class per feature, see the table above)
├── WEB-INF/web.xml                            deployment descriptor
└── WEB-INF/lib/                               MySQL, PostgreSQL, JSON and JSch jars
```

## Requirements

* JDK 8+
* Apache Tomcat 9 (Servlet 4.0 container)
* MySQL 5.7+/8.x for the master and clients (PostgreSQL optional)
* Network access from the D-Brains host to every database server (set MySQL `bind-address` to a reachable
  address and create a user that is allowed to connect remotely - see [`Instruction.html`](Instruction.html))

## Getting started

1. Clone the repository and open it as a *Dynamic Web Project* in Eclipse / your IDE (the project root is the web content root).
2. Make sure the jars in `WEB-INF/lib` are on the build path and deploy the project to Tomcat 9.
3. Create the meta databases used by the application (`loguser`, `user`) on the master server.
4. Open `http://localhost:8080/<context-path>/`, sign up, add your servers and start synchronising.

## Tech stack

Java · Servlets / JSP · JDBC · MySQL · PostgreSQL · JSch (SSH) · HTML · CSS · JavaScript

## Status

D-Brains was built as a learning / prototype project. It is meant for trusted networks - review the credential handling
before using it with production data.

## Author

**Gokul** - [@gokul-s-techie](https://github.com/gokul-s-techie)
