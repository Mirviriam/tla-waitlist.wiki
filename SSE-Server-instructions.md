###### Download and build the SSE Server

Explanation
1. Call the .env file in your `waitListApp` directory to ensure variables are still active, if it works it should output some messages 
2. Download / Clone the repo [`the-ditanian-fleet/sse-server`](/the-ditanian-fleet/sse-server)
3. Build a Docker image
4. Start the server using the .env file variable `SSE_SECRET` 

Alternatively to step 3 you can directly feeding the environmental variable in SSE_SECRET variable from command line, but it makes for very fiddly / slow developmental experience

Instructions
<details>
   <summary>CLI Prompts</summary>
   
   ```
   source .env
   git clone https://github.com/the-ditanian-fleet/sse-server
   docker build . -t tdf/sse
   docker run --env SSE_SECRET=$SSE_SECRET tdf/sse
   ```
</details>
