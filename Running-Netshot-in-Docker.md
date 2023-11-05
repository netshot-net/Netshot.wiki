# Using Compose to run all components

The fastest way to run Netshot is to use Docker Compose to start all required components.

Save this into a file called `docker-compose.yml`:

```yaml
services:
  netshot:
    image: ghcr.io/netfishers-onl/netshot:latest
    environment:
      NETSHOT_DB_URL: "jdbc:postgresql://database/netshot01"
      NETSHOT_DB_USERNAME: "netshot"
      NETSHOT_DB_PASSWORD: "change_this_pass"
      NETSHOT_DB_ENCRYPTIONPASSWORD: "change_this_pass_too"
      NETSHOT_HTTP_TRUSTXFORWARDEDFOR: "true"
    labels:
      traefik.docker.network: ${COMPOSE_PROJECT_NAME}_front
      traefik.http.routers.netshot-https.rule: "PathPrefix(`/`)"
      traefik.http.routers.netshot-https.tls: true
      traefik.http.routers.netshot-https.entrypoints: "web-secure"
      traefik.http.services.netshot.loadbalancer.server.port: "8080"
    expose:
      - 8080
    depends_on:
      - database
    ports:
      - "162:1162/udp"
      - "514:1514/udp"
    networks:
      - front
      - database

  database:
    image: postgres:15
    restart: always
    environment:
      POSTGRES_PASSWORD: "change_this_pass"
      POSTGRES_USER: "netshot"
      POSTGRES_DB: "netshot01"
    volumes:
      - "dbdata:/var/lib/postgresql/data"
    expose:
      - 5432
    networks:
      - database

  rproxy:
    image: traefik:v2.10
    command:
      - --api.insecure=true
      - --providers.docker
      - --entrypoints.web.address=:80
      - --entrypoints.web-secure.address=:443
      - --entrypoints.web.http.redirections.entryPoint.to=web-secure
      - --entrypoints.web.http.redirections.entryPoint.scheme=https
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    ports:
      - "80:80"
      - "443:443"
      - "127.0.0.1:8080:8080"
    networks:
      - front

volumes:
  dbdata:

networks:
  front:
  database:
```

Then you can start the stack:

```
docker compose up -d
```

You can try different versions of the Netshot container:
* `ghcr.io/netfishers-onl/netshot:latest` for the last release
* `ghcr.io/netfishers-onl/netshot:master` for the latest code
* `ghcr.io/netfishers-onl/netshot:sha-...` for a specific commit


# From code repository
## Compose stack

To fetch the current code, build and start Netshot (along with DB and reverse proxy containers):

```
git clone https://github.com/netfishers-onl/Netshot
cd Netshot
docker compose up -d
````


## Local build of the container

```
# Select a specific version
VERSION=0.19.1
git clone https://github.com/netfishers-onl/Netshot
cd Netshot
git checkout v$VERSION
docker build -t netshot:$VERSION .
```
