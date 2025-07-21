To update the image on the docker hub : `docker build -t <dockerhub_username>/<dockerhub_repository>:<version> -f Dockerfile.prod .`

To try it locally : `docker run -d -p 8080:80 <dockerhub_username>/<dockerhub_repository>:<version>`

To push it on dockerhub : `docker push <dockerhub_username>/<dockerhub_repository>:<version>`

