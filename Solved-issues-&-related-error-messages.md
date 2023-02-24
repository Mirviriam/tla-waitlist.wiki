This is to serve as reminder of the little painful issues which creep back into the project as time goes on and the stack notes become so large we need to check list our processes.

### DATABASE_URL 
**Error**:

  something DATABASE_URL something

**Quick fix**:

  This is related to Luna's repo step 6 - [Backend Setup](https://github.com/luna-duclos/tla-waitlist#setup-and-run-the-backend)

**Context**:

  This specifically stems from use of SQLX in rust is a compiled language which means it needs all of the data ahead of time.  

  SQLX was not originally designed for this purpose with a compiled language, thus doesn't have the info it needs during compile time so it's designed as noted on front page of [SQLX](https://github.com/launchbadge/sqlx#compile-time-verification) repo to throw this error if you forget to put an environmental variable named `DATABASE_URL` with the correct format.