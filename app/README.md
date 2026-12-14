## start docker 
used ==>Instead of installing Python and all the application dependencies manually every time, you prepare an image containing what the application needs
docker_compose.yml==> manages multiple containers together
(app==>flask app/Mysql==>db)
1 image with 2 containers
to run containers==>docker compose up -d --build    
list the containers ==>docker ps
volume==>persistent data storage
to test Test persistence:
docker compose -f docker/docker-compose.yml down 
docker compose -f docker/docker-compose.yml up -d
then refresh the browser(port:5000)
the data entered should remains 