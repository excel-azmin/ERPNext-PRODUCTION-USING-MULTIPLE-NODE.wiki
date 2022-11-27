### Prerequisites

Init swarm with `--advertise-addr` static address.

```shell
docker swarm init --advertise-addr=X.X.X.X

docker swarm join-token worker
```

Note:

* Make sure the static IP of manager nodes don't change after restart.
* If `--advertise-addr` is not used, worker nodes may not be able to connect to manager after restart.

### Label the node

Run following on Master node:

```shell
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add mongo-node.data=true $NODE_ID
export WORKER_ID=$(docker node ls --filter "role=worker" | awk '{print $1}' | tail +2)
docker node update --label-add frappe-node.data=true $WORKER_ID
```



```

export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add frappe-node.data=true $NODE_ID
export WORKER_ID=$(docker node ls --filter "role=worker" | awk '{print $1}' | tail +2)
docker node update --label-add mongo-node.data=true $WORKER_ID

```

# Worker Node 

```
apt update && apt upgrade -y
apt install curl
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
rm get-docker.sh

```



### Add following section to rma-server and mongodb stacks

```yaml
    deploy:
      placement:
        constraints:
          - node.labels.mongo-node.data == true
          # - node.role==manager
```

### Add following section to mariadb and frappe stacks

```yaml
    deploy:
      placement:
        constraints:
          - node.labels.frappe-node.data == true
          # - node.role==worker
```