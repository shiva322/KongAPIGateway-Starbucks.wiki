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
   * database = cassandra 
   * cassandra_contact_points = 14.0.1.31,14.0.0.157,14.0.1.55 
   * cassandra_port = 9042
   * cassandra_keyspace = kong
   * cassandra_lb_policy = RoundRobin
   * cassandra_consistency = ONE
   * cassandra_repl_strategy = SimpleStrategy
   * cassandra_repl_factor = 2

5. Start Kong server 
   > http://ec2-54-193-93-209.us-west-1.compute.amazonaws.com:8001/

![Kong Server](https://github.com/shiva322/KongAPIGateway-Starbucks/blob/master/kong_server_ping.png)
 
 
