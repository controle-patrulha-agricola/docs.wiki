## 📚 Como gerar uma docker image do svc-tratores ? 
- cd ./svc-teste/colmeia
- docker build -t imagem-svc-trator .
- docker images
- 
- docker compose up
-
- docker tag imagem-svc-trator joaquimeulalio/imagem-svc-trator:v0.0.3
- docker push joaquimeulalio/imagem-svc-trator:v0.0.3 
  - obs: tem que estar logado no dockerhum como joaquimeulalio


## 📚 SEM DOCKER-COMPOSE
- docker rm postgres-colmeianew
- docker run --name postgres-colmeianew   -e POSTGRES_USER=colmeianew   -e POSTGRES_PASSWORD=1234   -e POSTGRES_DB=teste   -p 5432:5432   -d postgres:15



==========================================================
## 📚 janelas: 
1) `cd svc-teste/colmeia; go run .`  
2) general  
3)  
  1.1) `watch docker ps`  
  1.2) `watch docker ps -a`  
  2.1) `watch -n 1 'netstat -tupan | egrep "5432|8081"'`  
  2.2) `watch docker volume ls`  
4)  
  1.1) `watch docker images`  
  1.2) general

## 📚 docker hub
- https://hub.docker.com/
- joaquimeulalio tat*20
- docker login (dispara firefox) 
  - 'docker login -u <username>'
  - docker info | grep Username (pra ver se logado)
- docker search postgres
- *** docker tag  imagem-svc-trator  joaquimeulalio/imagem-svc-trator:old
  - Isso é necessário para enviar ao Docker Hub, pois ele exige que as imagens tenham o formato:
  - `dockerhub-username` / `nome-da-imagem` : `tag`
- *** docker push joaquimeulalio/imagem-svc-trator:old


## 📚 github
- git tag colmeia-v0.0.1
- docker images
- git push origin colmeia-v0.0.1