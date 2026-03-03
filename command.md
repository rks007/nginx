docker run -d \
  --name nginx-server \
  -p 80:80 \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf \
  nginx


  ![alt text](image.png)
  ![alt text](image-1.png)