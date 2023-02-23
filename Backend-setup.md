
###### Setup and run the Backend
1. Navigate to the `backend/` directory
2. Create a config.toml file and populate the environment variables:
   * Use `openssl rand -hex 32` to generate a new app `token_secret`
   * ESI `client_id` and `client_secret` values come from step 2
   * SSE `secret` should be the same as the `SSE_SECRET` used when launching the SSE server
3. Run the `shrink-sde.sh` script
4. Login to mysql, and create a database called `waitlist`
5. Copy the SQL query files from the sql directory or wiki to the backend folder and execute them:
   * [sql/importMe.sql](https://github.com/Mirviriam/tla-waitlist/wiki/importMe.sql) or [sql/importMe.rb](https://github.com/Mirviriam/tla-waitlist/wiki/importMe.rb)
   * Note you can only run this one after working down to step 
6. Set environment variables using export: `DATABASE_ENGINE=mysql` and `DATABASE_URL=mysql://usrname:passwd@localhost/waitlist?ssl-mode=disabled` 
7. Compile the code using `cargo build --release --no-default-features --features=mysql`
8. Run the server
9. Run the frontend (see section on frontend)
10. Click on login and complete the SSO workflow with at least one character
11. From `backend` terminal / console Insert a record in the `admin` table to give yourself `council` permissions, by copying  from the `sql/grandCouncil.sql` or from wiki [grantCouncil.sql](https://github.com/Mirviriam/tla-waitlist/wiki/grantCouncil.sql) and executing it with below directions
12. Navigate to the Fleet page and "ESI re-auth as FC"

<details>
   <summary>CLI Prompts - New method</summary>
   
   ```

   Move all the SQL & Shell (sh) files we need from SQL into backend directory
        * Note the .sh files might already be in backend
	Execute them 
	Run sql user configuration script 
		sh ConfigBackEndDB.sh
	Run the database setup
		mysql --user=DATABASE_USER --password=$DATABASE_PASS $DATABASE_NAME < importMe.sql
	You have to start SSE, backend & frontend, then go webpage sign in to one of your characters.  Which generates records from CCP in our mysql server.
	Run the admin creation tool
		mysql --user=$DATABASE_USER --password=$DATABASE_PASS $DATABASE_NAME < grantCouncil.sql
   ```
</details>

<details>
   <summary>CLI Prompts - Old method</summary>
   
   ```
   # Setup app (steps 1-3)
   cd backend/
   cp config.example.toml config.toml & nano config.toml
   sh shrink-sde.sh

   # Setup Database (step 4-5)
   mysql -u root -p
   CREATE DATABASE IF NOT EXISTS waitlist;
   use waitlist;
   
   # Now copy and paste and run the mysql.sql script

   
   # Start backend (step 6-8)
   export DATABASE_ENGINE=mysql
   export DATABASE_URL=mysql://usrname:passwd@localhost/waitlist?ssl-mode=disabled
   cargo build --release --no-default-features --features=mysql
   cargo run

   # Now build and run frontend in a separate shell (step 9, also see section below)

   # Final things (step 10-12)
   mysql -u root -p
   use waitlist;
   INSERT INTO admin (character_id, role, granted_at, granted_by_id)
   SELECT
       id AS character_id,
       'council' AS role,
       CURRENT_TIMESTAMP() AS granted_at,
       id AS granted_by_id
   FROM `character` WHERE name = 'YOUR CHARACTER NAME';
   ## Quit the shell using 'exit;'

   ```
</details>
