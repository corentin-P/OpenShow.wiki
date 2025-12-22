1. Update the image locally : `docker build -t <dockerhub_username>/<dockerhub_repository>:<version> -f Dockerfile.prod .`

2. Try it locally : `docker run -d -p 8080:80 <dockerhub_username>/<dockerhub_repository>:<version>`

3. Push it on dockerhub : `docker push <dockerhub_username>/<dockerhub_repository>:<version>`

4. Get the dist file from the container : `docker cp <containerId>:/usr/share/nginx/html ./dist`
