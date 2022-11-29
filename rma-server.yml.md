```
version: '3.7'

services:
  global-mongodb:
    image: 'bitnami/mongodb:4.2.8'
    environment:
      - MONGODB_ADVERTISED_HOSTNAME=global-mongodb
      - MONGODB_REPLICA_SET_MODE=primary
      - MONGODB_REPLICA_SET_KEY=ExcelMongoReplicaTest963
      - MONGODB_ROOT_PASSWORD=admin2022
      - MONGODB_USERNAME=rma-server
      - MONGODB_PASSWORD=admin2022
      - MONGODB_DATABASE=rma-server
    volumes:
      - 'mongodb-vol:/bitnami/mongodb'
    networks:
      - mongodb-network
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.mongo-node.data == true  

  mongodb-secondary:
    image: 'bitnami/mongodb:4.2.8'
    depends_on:
      - global-mongodb
    environment:
      - MONGODB_ADVERTISED_HOSTNAME=mongodb-secondary
      - MONGODB_REPLICA_SET_MODE=secondary
      - MONGODB_INITIAL_PRIMARY_HOST=global-mongodb
      - MONGODB_INITIAL_PRIMARY_PORT_NUMBER=27017
      - MONGODB_INITIAL_PRIMARY_ROOT_PASSWORD=admin2022
      - MONGODB_REPLICA_SET_KEY=ExcelMongoReplicaTest963
      - MONGODB_USERNAME=rma-server
      - MONGODB_PASSWORD=admin2022
      - MONGODB_DATABASE=rma-server

    networks:
      - mongodb-network
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.mongo-node.data == true  

  mongodb-arbiter:
    image: 'bitnami/mongodb:4.2.8'
    depends_on:
      - global-mongodb
    environment:
      - MONGODB_ADVERTISED_HOSTNAME=mongodb-arbiter
      - MONGODB_REPLICA_SET_MODE=arbiter
      - MONGODB_INITIAL_PRIMARY_HOST=global-mongodb
      - MONGODB_INITIAL_PRIMARY_PORT_NUMBER=27017
      - MONGODB_INITIAL_PRIMARY_ROOT_PASSWORD=admin2022
      - MONGODB_REPLICA_SET_KEY=ExcelMongoReplicaTest963

      - MONGODB_USERNAME=rma-server
      - MONGODB_PASSWORD=admin2022
      - MONGODB_DATABASE=rma-server
    networks:
      - mongodb-network
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.mongo-node.data == true  

volumes:
  mongodb-vol:
    driver: local

networks:
  mongodb-network:
    name: mongodb-network
    attachable: true    

# DB_NAME=rma-server
# RMA_SERVER_VERSION=2.0.0-alpha.4
# RMA_WARRANTY_VERSION=2.0.0-alpha.4
# RMA_FRONTEND_VERSION=2.0.0-alpha.4
# DB_USER=rma-server
# DB_PASSWORD=admin2022
# CACHE_DB_NAME=cache-db
# CACHE_DB_USER=cache-db
# CACHE_DB_PASSWORD=admin2022
# SITE=drill-rma.pixfar.com
# WARRANTY_SITE=drill-warranty.pixfar.com

```