Docker will likely be phased out as the primary containerization platform in favor of Kubernetes. That will happen later in the project when it's ready for IoT, though.

Here you'll find: general how-to's for setting up the tech stack with Docker, and other useful things.

### Install Docker

Convenience script

```
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

[https://docs.docker.com/install/linux/docker-ce/ubuntu/](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

### Cockroach DB in Docker

Setup a network for CRDB

```bash
sudo docker network create -d bridge roachnet
```

Start the first container, 'roach1'

```bash
sudo docker run -d \
--name=roach1 \
--hostname=roach1 \
--net=roachnet \
-p 26257:26257 -p 8080:8080  \
-v "${PWD}/cockroach-data/roach1:/cockroach/cockroach-data"  \
cockroachdb/cockroach:v19.2.0 start \
--insecure \
--join=roach1,roach2,roach3
```

Start the other two containers, 'roach2' & 'roach3'

*Notice the ports are not directly forwarded for the following containers.*

```bash
sudo docker run -d \
--name=roach2 \
--hostname=roach2 \
--net=roachnet \
-v "${PWD}/cockroach-data/roach2:/cockroach/cockroach-data" \
cockroachdb/cockroach:v19.2.0 start \
--insecure \
--join=roach1,roach2,roach3
```

```bash
sudo docker run -d \
--name=roach3 \
--hostname=roach3 \
--net=roachnet \
-v "${PWD}/cockroach-data/roach3:/cockroach/cockroach-data" \
cockroachdb/cockroach:v19.2.0 start \
--insecure \
--join=roach1,roach2,roach3
```

One-time initialization, of the cluster, in 'roach1'

```bash
sudo docker exec -it roach1 ./cockroach init --insecure
```

[https://www.cockroachlabs.com/docs/v19.2/start-a-local-cluster-in-docker-linux.html](https://www.cockroachlabs.com/docs/v19.2/start-a-local-cluster-in-docker-linux.html)

### Kafka in Docker

[https://blog.k2datascience.com/running-kafka-using-docker-332207aec73c](https://blog.k2datascience.com/running-kafka-using-docker-332207aec73c)

### Elasticsearch in Docker

*Optional*: pull the image

This will setup an insecure single-node "cluster" for testing.

```bash
sudo docker pull docker.elastic.co/elasticsearch/elasticsearch:7.4.2
```

```bash
sudo docker run \
-p 9200:9200 -p 9300:9300 \
-e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.4.2
```

[https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html)