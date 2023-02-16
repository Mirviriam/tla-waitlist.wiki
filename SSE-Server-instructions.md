###### Download and build the SSE Server

Explaination
1. Download / Clone the repo [`the-ditanian-fleet/sse-server`](/the-ditanian-fleet/sse-server)
2. Build a Docker image
3. Start the server using the .env file variable `SSE_SECRET`

Instructions
<details>
   <summary>CLI Prompts</summary>
   
   ```
   git clone https://github.com/the-ditanian-fleet/sse-server
   docker build . -t tdf/sse
   docker run --env SSE_SECRET=$SSE_SECRET tdf/sse
   ```
</details>
