-----docker containerization------

docker build -t myweb:v1 .
docker run -d -p 8080:80 myweb:v1