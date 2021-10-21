# Asennus
Suositeltu Windows-asennus paketti,löytyy osoitteesta [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/)

Asennushakemisto on `C:\Program Files\PostgreSQL\10` ja datahakemisto on `C:\Program Files\PostgreSQL\10\data`

Versio 10.18 (viimeisin virallisesti Windows 10:lle tuettu) `Postgres` -käyttäjä salasana  `Q2werty`
Palvelin kuuntelee TCP-porttia `5432`
Tietokantojen oletusaakkostus (locale) `Finnish, Finland`

| Asetus | Arvo
| -- | -- |
Installation Directory | C:\Program Files\PostgreSQL\10
Server Installation Directory |	C:\Program Files\PostgreSQL\10
Data Directory | C:\Program Files\PostgreSQL\10\data
Database Port |	5432
Database Superuser | postgres
Operating System Account | NT AUTHORITY\NetworkService
Database Service | postgresql-x64-10
Command Line Tools Installation Directory | C:\Program Files\PostgreSQL\10
pgAdmin4 Installation Directory | C:\Program Files\PostgreSQL\10\pgAdmin 4
Stack Builder Installation Directory | C:\Program Files\PostgreSQL\10

### Stackbuilder komponentit
Valitut kompomentit

* Language Pack v. 2
* PGBouncer
* Slony-I
* PostGIS v.3
* Apache web server
* Ajurit (Npgsql, JDBC, ODBC 64)



| Asetus | Arvo |
| -- | -- |
Web-palvelun hakemisto | C:\Program Files (x86)\edb\pem\httpd
 Apache portti | `8080`
 .NET-ajurien asennushakemisto | C:\Program Files (x86)\PostgreSQL\Npgsql 
JDBC-ajurin hakemisto | C:\Program Files (x86)\PostgreSQL\pgJDBC
ODBC-ajurien hakemisto | C:\Program Files\PostgreSQL\psqlODBC
pgBouncer-portti | `6432`