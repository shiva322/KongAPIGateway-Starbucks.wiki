1. Study on cassandra architecture 
    > https://docs.datastax.com/en/cassandra/2.1/cassandra/architecture/architectureTOC.html

2. Create 3 node Cluster configuration in aws - <br/>
   * Launch 3 EC2 Instances (us-west-1b/1c) and install cassandra
     >  http://cassandra.apache.org/download/

   ![Cassandra Nodes](https://github.com/shiva322/KongAPIGateway-Starbucks/blob/master/cassandra_nodes.png)

   * cassandra nodes ipv4 addresses -
     1. node 1 : 14.0.1.31 (us-west-1b) 
     2. node 2 : 14.0.0.157 (us-west-1c)
     3. node 3 : 14.0.1.55 (us-west-1b) 

![CassandraCluster](https://github.com/shiva322/KongAPIGateway-Starbucks/blob/master/cassandra_cluster.png)
 
      key configuration attributes in all three nodes -
       1. cluster_name - Kong Database Cluster
       2. seed_provider:  -seeds: "14.0.1.31"  #cassandra-node-1
       3. listen_address: 14.0.0.157 #respective cassandra-node private ipv4 address
       4. rpc_address: 14.0.0.157  #respective cassandra-node private ipv4 address
       5. endpoint_snitch: Ec2Snitch
       6. request_scheduler: org.apache.cassandra.scheduler.RoundRobin
       7. replication factor is 1

3. run a query on cassandra node

![Cqlsh Query](https://github.com/shiva322/KongAPIGateway-Starbucks/blob/master/cqlsh_query.png)

     
