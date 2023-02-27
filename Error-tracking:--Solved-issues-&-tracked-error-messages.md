# Resolved

This first section is to serve as reminder of the little painful issues which creep back into the project as time goes on and the stack notes become so large we need to check list our processes.

### DATABASE_URL 
**Error**:

 > something DATABASE_URL something

**Quick fix**:

 > This is related to Luna's repo step 6 - [Backend Setup](https://github.com/luna-duclos/tla-waitlist#setup-and-run-the-backend)

**Context**:

 > This specifically stems from use of SQLX in rust is a compiled language which means it needs all of the data ahead of time.  

 > SQLX was not originally designed for this purpose with a compiled language, thus doesn't have the info it needs during compile time so it's designed as noted on front page of [SQLX](https://github.com/launchbadge/sqlx#compile-time-verification) repo to throw this error if you forget to put an environmental variable named `DATABASE_URL` with the correct format.

### Can't connect to local MySQL server through socket

> mysql  
> ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/var/run/mysqld/mysqld.sock' (2)

**Fix**:
                                                                                                                                                                                                       
> service mysql start
       
mysql>

### ERROR 1046 (3D000): No database selected 

└─# mysql
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.32 MySQL Community Server - GPL

Copyright (c) 2000, 2023, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> INSERT INTO waitlist (name, is_open, is_archived) values ("TDF HQ", 0, 0);
ERROR 1046 (3D000): No database selected
mysql> use waitlist_m1rv;
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed

### waitlist not available

> mysql> use waitlist_m1rv;

Database changed

> mysql> INSERT INTO waitlist (name, is_open, is_archived) values ("TDF HQ", 0, 0);
> Query OK, 1 row affected (0.08 sec)


# Unsolved

### Redirect URL fills with wrapped / parsed string

> http://localhost:3000/auth/%3C!doctype%20html%3E%3Chtml%20lang=%22en%22%3E%3Chead%3E%3Cmeta%20charset=%22utf-8%22/%3E%3Cmeta%20name=%22viewport%22%20content=%22width=device-width,initial-scale=1%22/%3E%3Cmeta%20name=%22theme-color%22%20content=%22#000000%22/%3E%3Ctitle%3ETLA:%20Three%20Letter%20Acronym%3C/title%3E%3Cscript%20defer=%22defer%22%20src=%22/static/js/main.a5a9cfb4.js%22%3E%3C/script%3E%3Clink%20href=%22/static/css/main.5efd662a.css%22%20rel=%22stylesheet%22%3E%3C/head%3E%3Cbody%3E%3Cnoscript%3EYou%20need%20to%20enable%20JavaScript%20to%20run%20this%20app.%3C/noscript%3E%3Cdiv%20id=%22root%22%3E%3C/div%3E%3C/body%3E%3C/html%3E

Back end shows:

> HTTP  25/02/2023 07:31:07 127.0.0.1 GET /auth/%3C!doctype%20html%3E%3Chtml%20lang=%22en%22%3E%3Chead%3E%3Cmeta%20charset=%22utf-8[%22/%3E%3Cmeta%20name=%22viewport%22%20content=%22width=device-width,initial-scale=1%22/%3E%3Cmeta%20name=%22theme-color%22%20content=%22

Extra details:

> NPM Build is erroring - stackoverflow reports tersers 14.x over more recent versions - [Link](https://stackoverflow.com/questions/54498596/how-do-i-resolve-the-react-app-error-for-npm-run-build-failed-to-compile-faile)

Debugger for google chrome:

> Failed to load resource: the server responded with a status of 404 (Not Found)

Backend:

```
SELECT character_id FROM refresh_token; rows: 0, elapsed: 1.229ms
thread 'tokio-runtime-worker' panicked at 'can not convert float seconds to Duration: value is either too big or NaN', /usr/src/rustc-1.63.0/library/core/src/time.rs:744:23
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
SELECT id FROM fleet; rows: 0, elapsed: 590.387µs
GET / text/html:
   >> No matching routes for GET / text/html.
   >> Responding with registered (not_found) 404 catcher.
[2023-02-25 07:30:49.041729521 UTC] GET "/" 404 Not Found 0.000885304
   >> Response succeeded.
GET /favicon.ico image/avif:
   >> No matching routes for GET /favicon.ico image/avif.
   >> Responding with registered (not_found) 404 catcher.
[2023-02-25 07:30:49.206142063 UTC] GET "/favicon.ico" 404 Not Found 0.000784351
   >> Response succeeded.
SELECT id FROM fleet; rows: 0, elapsed: 1.018ms
SELECT id FROM fleet; rows: 0, elapsed: 688.396µs
....
SELECT id FROM fleet; rows: 0, elapsed: 675.524µs
GET /:
   >> No matching routes for GET /.
   >> Responding with registered (not_found) 404 catcher.
[2023-02-25 07:34:26.897006829 UTC] GET "/" 404 Not Found 0.00051713
   >> Response succeeded.
SELECT id FROM fleet; rows: 0, elapsed: 630.538µs

```

### Rust time.rs NAN / const overflow?

Error:

> thread 'tokio-runtime-worker' panicked at 'can not convert float seconds to Duration: value is either too big or NaN', 

Status:

> Unresolved - not sure its necessary - but also unsure how to implement work

Located in our server as part of rust framework

> /usr/src/rustc-1.63.0/library/core/src/time.rs:744:23

 
Documentation:  https://doc.rust-lang.org/stable/std/time/struct.Duration.html
Discussion: https://users.rust-lang.org/t/duration-from-float-without-panic/47528/9
Issue 3 of 5 on repo: https://github.com/rust-lang/rust/issues/72440
Pull request possibly offering alternative in 1.58.1:  https://github.com/rust-lang/rust/pull/89542

### Cookies not set after signing successfully & ESI setup, but changing user to admin via page makes all pages blank after sign in again

```
SELECT id FROM fleet; rows: 0, elapsed: 1.321ms
SELECT id FROM fleet; rows: 0, elapsed: 1.431ms
SELECT id FROM fleet; rows: 0, elapsed: 574.881µs
GET /api/auth/whoami:
   >> Matched: (whoami) GET /api/auth/whoami
   >> `AuthenticatedAccount` request guard failed: MissingCookie.
   >> Outcome: Failure
   >> Responding with registered (not_authorized) 401 catcher.
[2023-02-23 21:20:58.375068052 UTC] GET "/api/auth/whoami" 401 Unauthorized 0.002139049
   >> Response succeeded.
GET /api/v2/announcements:
   >> Matched: (list) GET /api/v2/announcements
SELECT id, message, is_alert …; rows: 0, elapsed: 4.317ms

SELECT
  id,
  message,
  is_alert AS `is_alert!: bool`,
  pages,
  created_by_id,
  created_at,
  revoked_by_id,
  revoked_at
FROM
  announcement
WHERE
  revoked_at IS NULL

   >> Outcome: Success
[2023-02-23 21:20:58.413593216 UTC] GET "/api/v2/announcements" 200 OK 0.007171257
   >> Response succeeded.
SELECT id FROM fleet; rows: 0, elapsed: 317.891µs
SELECT id FROM fleet; rows: 0, elapsed: 311.767µs
SELECT id FROM fleet; rows: 0, elapsed: 1.289ms
SELECT id FROM fleet; rows: 0, elapsed: 1.321ms
SELECT id FROM fleet; rows: 0, elapsed: 1.142ms
GET /api/auth/login_url?:
   >> Matched: (login_url) GET /api/auth/login_url?<alt>&<fc>
   >> Outcome: Success
[2023-02-23 21:21:26.377369846 UTC] GET "/api/auth/login_url?" 200 OK 0.000723342
   >> Response succeeded.
SELECT id FROM fleet; rows: 0, elapsed: 457.892µs
```