Firstly install docker, on a mac you can use [Homebrew](https://brew.sh) `brew cask install docker` on any other platform just follow [these instructions](https://docs.docker.com/install/).

## Using Docker compose

To run an instance of Boost with database and admin panel all configured you can use docker compose.

```bash
docker-compose up
```
or
```bash
make run
```
*More on `make` on [Makefile page](https://github.com/LiveUI/Boost/wiki/Makefile)*

## Using Dockerfile

The basic setup to run Boost using docker could be as follows:

```bash
docker run \
    -e APICORE_DATABASE_DATABASE=boost \
    -e APICORE_DATABASE_HOST=postgre.example.com \
    -e APICORE_DATABASE_PASSWORD=MySup3rS3cr£tP4ssword \
    -e APICORE_DATABASE_PORT=5432 \
    -e APICORE_DATABASE_USER=boost \
    -e APICORE_JWT_SECRET= SOMETHINGmoreSECRETthenTHIS \
    -e APICORE_SERVER_NAME=Booster \
    -e APICORE_SERVER_URL=http://appstore.example.com \
    -e APICORE_STORAGE_LOCAL_ROOT=/home/Boost \
    liveui/boost
```

All parameters available are listed on [Custom app configuration](https://github.com/LiveUI/Boost/wiki/Custom-app-configuration) page.

#### Docker on macOS

It is very easy to run Boost from a Docker on macOS. If you have your PostgreSQL database hosted locally you can run something like:

```bash
docker run \
    -e APICORE_DATABASE_DATABASE=boost \
    -e APICORE_DATABASE_HOST=docker.for.mac.host.internal \
    -e APICORE_DATABASE_PASSWORD=MySup3rS3cr£tP4ssword \
    -e APICORE_DATABASE_USER=boost \
    -e APICORE_JWT_SECRET=SOMETHINGmoreSECRETthenTHIS \
    -e APICORE_SERVER_NAME=Booster \
    -e APICORE_STORAGE_LOCAL_ROOT=/home/Boost \
    -p 80:8080 \
    liveui/boost
```

where `docker.for.mac.host.internal` points to the IP address of your host, whatever it is while `-p 80:8080` exposes internal port 8080 (used by Boost) to your port 80. Try `http://localhost/ping` to test.

For the full set of available environmental variables please refer to the [Configuration](https://github.com/LiveUI/Boost/wiki/Custom-app-configuration#environmental-variables).