1. Study on API Gateway and Kong 
   > https://getkong.org/about/
   
   > https://auth0.com/blog/an-introduction-to-microservices-part-2-API-gateway/

2. Launch aws instance and install kong 
   > https://getkong.org/install/ubuntu/

![Kong Node](https://github.com/shiva322/KongAPIGateway-Starbucks/blob/master/kong_node.png)

3. Configure kong Nginx server seetings
   * proxy_listen = 14.0.0.167:8000
   * admin_listen = 14.0.0.167:8001 

4. Configure kong with cassandra datastore