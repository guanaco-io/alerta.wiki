See https://github.com/alerta/docker-alerta for full documentation.

Using docker-compose, a local Alerta instance can be set up in minutes using the following docker-compose.yml file:

```yaml
version: '2.1'
services:
  alerta-web:
    image: alerta/alerta-web
    ports:
      - "8282:80"
    depends_on:
      - alerta-db
    environment:
      - MONGO_URI=mongodb://alerta-db:27017/monitoring
      - BASE_URL=/alerta/api
    volumes:
      - /var/local/docker-compose/alerta/config.js:/app/config.js

    restart: always
  alerta-db:
    image: mongo
    volumes:
      - /var/local/data/alerta-mongo:/data/db
    restart: always
```