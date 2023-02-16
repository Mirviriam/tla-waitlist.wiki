_All instructions will be summarized & then explicit Command Line Interface (CLI) Prompt will be shown below_

#### SSE Service

###### Setup file structure & .env file

Explanation of steps
1. Create a directory not in the www, likely in SRV which is site specific server directory
2. Move into that directory
3. We will copy the Example.env file with name `.env` to the new directory
4. Fill in your choices
  * Usernames & passwords (don't use same users or passwords)
  * secrets (see ESI setup step for that secret & we will use rand command for our services)
  * URLs of your application, callback etc
  * leave ones you haven't been instructed to setup blank until instructions call for them

Instructions
<details>
   <summary>CLI Prompts</summary>
   
   ```
   cd /srv    (if you're following our recommendation)
   mkdir waitListApp
   cd waitListApp
   cp Example.env .env
   openssl rand -hex 32 & copy this into the SSE_secret key field 
   ```
</details>




