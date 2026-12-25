# Election Collation and Transmission System

Collects and collates election results from party agents.

## Features

- Agents submit results for their area
- Supervisors (party coordinators) add agents and view results
- Admins manage parties, coordinators, states, LGAs, towns and election types
- Public results page

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/ecollation_system.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`, `supervisor/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `ecollation` and import `sql/ecollation.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`.
6. Start Apache and MySQL, then open `http://localhost/ecollation_system/`.

## Database tables

`agent`, `coordinator`, `election`, `election_type`, `lga`, `login`, `party`, `state`, `town`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `library/` | Helper functions |
| `sql/` | Database file |
| `supervisor/` | Supervisor pages |
| `user/` | User pages |
