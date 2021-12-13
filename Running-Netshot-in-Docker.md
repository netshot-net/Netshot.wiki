# Building the container

```
# Select a specific version
VERSION=0.16.3
git clone https://github.com/netfishers-onl/Netshot
cd Netshot
git checkout v$VERSION
docker build -t netshot:$VERSION .
```

# Starting the container

```
docker run netshot:$VERSION
````

# Using docker-compose to run all components

The docker-compose example file provided in the repository starts Netshot along with a PostgreSQL database and a reverse proxy.
```
docker-compose up -d
```