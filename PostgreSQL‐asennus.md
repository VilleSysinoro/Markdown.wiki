# Asetukset
```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5433
Database Superuser: postgres
Superuser Password: Q2werty
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\MikaVainio\AppData\Local\Temp\install-postgresql.log
```

# Tietokannan luominen
```sql
-- Database: testaus
 
-- DROP DATABASE IF EXISTS testaus;
 
CREATE DATABASE testaus
    WITH
    OWNER = postgres
	TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```
> 💡 Jos Query Editor painike ei aktivoidum valitse tietokannaksi `pstgres`, jolloinka painike aktivoituu ja kopioi edellinen skripti editorin ikkunaan ja paina suorita-painiketta (kolmio).
