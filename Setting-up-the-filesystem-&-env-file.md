_All instructions will be summarized & then explicit Command Line Interface (CLI) Prompt will be shown below_

###### Setup file structure & .env file

Explanation of steps
1. Create a directory not in the www, likely in `/SRV` which is site specific server directory - the git clone commands for the SSE & the TLA-Waitlist will run from this directory it will be considered the project home.  You can make a folder to old them all & keep this project separate from your others.  I just put them in `/srv/waitListApp`.
2. Move into that directory
3. We will copy the `Example.env` file with name `.env` to the new directory
4. Fill in your choices
  * Usernames & passwords (don't use same users or passwords)
  * secrets (see ESI setup step for that secret & we will use rand command for our services)
  * URLs of your application, callback etc
  * leave ones you haven't been instructed to setup blank until instructions call for them by luna or my guide like the SSE secret etc

Instructions
<details>
   <summary>CLI Prompts - Setting up the file system</summary>
   
   ```
   cd /srv    (if you're following our recommendation)
   mkdir waitListApp
   cd waitListApp
   touch .env
   Copy contents from below example
   openssl rand -hex 32 & copy this into the SSE_secret key field 
   ```
</details>

### Using .env files

* If you use the env file to save time typing you will have to run `source .env` 

* The files have to be from the folder they are stored each time you login, open a new terminal, restart services, etc.  

* You can use `ls -la` to check for the presence of the files.

* You can see the content of the files you can `cat <filename>`, in this case `cat .env`

<details>
   <summary>CLI Prompts - Making an .env file</summary>

   ```
   export DATABASE_ENGINE=mysql
   echo "DATABASE_ENGINE:  $DATABASE_ENGINE"

   export SSE_SECRET={INSERT STRING with generated code for the SSE}
   echo "SSE_SECRET:  $SSE_SECRET"

   export DATABASE_NAME={INsert DB name}
   echo "DATABASE_NAME:  $DATABASE_NAME"

   export DATABASE_USER={INsert DB user}
   echo "DATABASE_USER:  $DATABASE_USER"

   export DATABASE_PASS={INsert DB password}
   echo "DATABASE_PASS:  $DATABASE_PASS"

   export DATABASE_URL="mysql://$DATABASE_NAME:$DATABASE_PASS@127.0.0.1/$DATABASE_NAME?ssl-mode=disabled"
   echo "DATABASE_URL:  $DATABASE_URL"
   ```
To use this do `source .env`

</details>

### Service start up scripts
Extra files for less typing when start / restarting services
 
Be sure to change the path to your folders to whatever you made - in my case it was:

 `/srv/.env` then moving into `tla-waitlist/backend` & `tla-waitlist/backend` 

front end for one project

The other was:

 `/srv/waitlist/.env`
 `/srv/waitlist/tla-waitlist/backend`
 `/srv/waitlist/tla-waitlist/front`

<details>
   <summary>CLI Prompts - Starting SSE Server</summary>

  ```
  touch .start_sse

  vi .start_sse
  hit 'i' key for insert
  paste in the following:
  
  source .env
  docker run --env SSE_SECRET=$SSE_SECRET tdf/sse

  hit the 'esc' for escape key
  do ":wq"  to write & exit
  ```
  To use the file in the project home you just type `source .start_sse`

</details>

<details>
   <summary>CLI Prompts - Making a Startup Backend script </summary>

  
  ```
  touch .start_be

  vi .start_be
  hit 'i' key for insert
  paste in the following:

  source .env
  service mysql start
  cd /srv/tla-waitlist/backend/
  cargo run

  hit the 'esc' for escape key
  do ":wq"  to write & exit
  ```
  To use the file in the project home you just type `source .start_be`

</details>
<details>
   <summary>CLI Prompts - Making a startup Front End script</summary>

  ```
  touch .start_fe

  vi .start_fe
  hit 'i' key for insert
  paste in the following:

  source .env
  cd /srv/tla-waitlist/frontend
  npm run start


  hit the 'esc' for escape key
  do ":wq"  to write & exit
  ```
  To use the file in the project home you just type `source .start_fe`
</details>