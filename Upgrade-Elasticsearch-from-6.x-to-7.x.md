```
# go to growi-docker-compose workdir
cd growi

# stop
docker-compose stop

# remove current elasticsearch container, image and volume
docker-compose rm elasticsearch
docker rmi growi_elasticsearch:latest
docker volume rm growi_es_data

# rebuild container images
git pull
docker-compose build

# start
docker-compose up
```