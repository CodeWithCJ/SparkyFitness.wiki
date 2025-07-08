NGINX Proxy Manager

Here 192.168.1.111 is the IP address of my server
3004 is front end port and 3010 is SparkyFitness_server port

![image](https://github.com/user-attachments/assets/c5dc608a-e55b-483b-9bfd-6fb04c91b55e)


![image](https://github.com/user-attachments/assets/9993efbd-862a-4c9f-ae91-5f7884f0c22f)



![image](https://github.com/user-attachments/assets/a08a7636-50f9-4a42-b9f0-de620748a466)


Example Env variable I have it in my configuration:

``
SPARKY_FITNESS_DB_NAME=sparkyfitness_db  
SPARKY_FITNESS_DB_USER=sparky  
SPARKY_FITNESS_DB_PASSWORD=password  
SPARKY_FITNESS_SERVER_PORT=3010  
SPARKY_FITNESS_FRONTEND_URL=https://fitness.domain.com  
SPARKY_FITNESS_LOG_LEVEL=INFO  
NODE_ENV=production  
TZ=Etc/UTC  
SPARKY_FITNESS_API_ENCRYPTION_KEY=STRONG_KEY  
JWT_SECRET=STRONG_KEY  
``
