Notes

https://success.docker.com/article/docker-ee-best-practices

https://www.youtube.com/watch?v=vgrnkAUU8pY ( EE Architecture) 

## # **Docker EE - Advanced **

### UCP managers - configuration for the cluster and scheduler 

Prod setting - 3 ,5 ,7 managers ( High Availability) 
UCP managers talk to each other using Docker Swarm Kit for Orchestration
UCP managers schedule application to run on UCP workers

	1. UCP controller - Takes all incoming requests(default 443)  and route these requests to other containers within ## ### UCP
	2. UCP proxy - Secure TLS connection to Docker Engine
	3. Client Root CA -  Various users sign into UCP and run CLI commands in UCP
	4. Cluster Root CA - Allows various container within UCP to talk to each other over secure network
	5. Swarm1.X manager - Backward compatibility commands
	6. Metrics - CPU, Memory, I/O etc.
	7. UCP KV -  additional information for UCP configs ( related to Swarm manager) 
	8. Auth Containers - provide user authentication, identity and access control 
		a. AuthAPI - Take requests authentication and process them
		b. Auth worker - periodic jobs LDAP sync
		c. Auth Store - user identities stores here
UCP Volumes  - back containers with data , it remains locally on manager nodes and replicate to other managers but can choose backend array of our choice

## UCP workers- 

	1. UCP Agent - service task run on every worker node and match the state with the manager( or what manager says)
	2. UCP Proxy - score TLS connection
	3. Reconciler - UCP job to start a new container or correct the state of the running container
        4.  WorkLoads - run workloads on cluster