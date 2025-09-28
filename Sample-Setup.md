NGINX Proxy Manager

Here 192.168.1.111 is the IP address of my server. 3004 is front end port.

![image](https://github.com/user-attachments/assets/c5dc608a-e55b-483b-9bfd-6fb04c91b55e)


![image](https://github.com/user-attachments/assets/bf6f3ccb-4e5d-4dd1-81cc-75997b2c7182)




![image](https://github.com/user-attachments/assets/a08a7636-50f9-4a42-b9f0-de620748a466)


```
proxy_set_header Host $host;
proxy_set_header X-Real-IP $remote_addr;
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
add_header X-Content-Type-Options "nosniff";
proxy_set_header X-Forwarded-Ssl on;
```

<img width="550" height="600" alt="image" src="https://github.com/user-attachments/assets/6a4c0adc-fcb7-4d6c-9662-42974335d6cb" />



Example Env variable I have it in my configuration:

<pre>
```
SPARKY_FITNESS_DB_NAME=sparkyfitness_db
SPARKY_FITNESS_DB_USER=sparky
SPARKY_FITNESS_DB_PASSWORD=password
SPARKY_FITNESS_FRONTEND_URL=https://fitness.domain.com
SPARKY_FITNESS_LOG_LEVEL=INFO
NODE_ENV=production
TZ=Etc/UTC
SPARKY_FITNESS_API_ENCRYPTION_KEY=MY_STRONG_KEY
JWT_SECRET=MY_STRONG_KEY