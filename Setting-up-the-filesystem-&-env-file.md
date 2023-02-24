_All instructions will be summarized & then explicit Command Line Interface (CLI) Prompt will be shown below_

#### SSE Service

###### Setup file structure & .env file

Explanation of steps
1. Create a directory not in the www, likely in SRV which is site specific server directory - the git clone commands for the SSE & the TLA-Waitlist will run from this directory it will be considered the project home.  You can make a folder to old them all & keep this project separate from your others.  I just put them in `/srv` for convienance as nothing else will run on this server.
2. Move into that directory
3. We will copy the `Example.env` file with name `.env` to the new directory
4. Fill in your choices
  * Usernames & passwords (don't use same users or passwords)
  * secrets (see ESI setup step for that secret & we will use rand command for our services)
  * URLs of your application, callback etc
  * leave ones you haven't been instructed to setup blank until instructions call for them by luna or my guide like the SSE secret etc

Note:  If you use the env file to save time typing you will have to run `source .env` from where ever you put the file for all command prompt windows you make

Instructions
<details>
   <summary>CLI Prompts</summary>
   
   ```
   cd /srv    (if you're following our recommendation)
   mkdir waitListApp
   cd waitListApp
   touch .env
   Copy contents from below example
   openssl rand -hex 32 & copy this into the SSE_secret key field 
   ```
</details>

<details>
   <summary>CLI Prompts - M1rv's cheat .env file</summary>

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

</details>
