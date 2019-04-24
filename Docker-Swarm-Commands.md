Manager node 
—————————

1. docker swarm init

2. docker swarm join --token SWMTKN-1-2h9twjm1n2q4hocaxbwjtdc7289ikp7nj8l40vyk1p6qc9mtc8-3ds5o0hvdjlvl6xkvyobona5d 172.17.0.27:2377

Worker Node 
————————— 

1. token=$(docker -H 172.17.0.27:2345 swarm join-token -q worker) && echo $token
2. docker swarm join 172.17.0.27:2377 --token $token

Create Overlay Network

The overlay network is used to enable containers on different hosts to communicate. Under the covers, this is a Virtual Extensible LAN (VXLAN), designed for large scale cloud based deployments.

The following command will create a new overlay network called skynet. All containers registered to this network can communicate with each other, regardless of which node they are deployed onto.

$docker network create -d overlay skynet

Deploy Service

A service allows you to define how applications should be deployed at scale. By updating the service, Docker updates the container required in a managed way.

$docker service create --name http --network skynet --replicas 2 -p 80:80 katacoda/docker-http-server

$docker service ls

 Inspect State

$docker service ps http
$docker service inspect --pretty http

$docker service inspect --pretty http ( manager)

Using the ID of a node you can query individual hosts docker node ps $(docker node ls -q | head -n1)

Scale Service

docker service scale http=5


