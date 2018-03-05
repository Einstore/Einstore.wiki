<a href="https://github.com/LiveUI/Boost/wiki/Home" title=""><img src="https://github.com/LiveUI/Boost/raw/master/Other/Images/back.png" alt="" height="32" /></a>

> Please not that for all options you will need a PostgreSQL database running and accessible.

## Contents

* [Heroku](#heroku)
* [Docker](#docker)
* [Xcode](#xcode)
* [Kubernetes](#kubernetes)

## Heroku

Deploying to Heroku is super easy. Just click the button below and follow the onscreen instructions. You will need a PostgreSQL database which you can create as an add-on to your Heroku account. For more information about using PostgreSQL on Heroku [click here](https://devcenter.heroku.com/articles/heroku-postgresql).

[![Deploy Boost enterprise appstore to heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/LiveUI/Boost)

Following will be a configuration screen for your new app:

<img src="https://github.com/LiveUI/Boost/raw/master/Other/Images/Screens/heroku-add.png" alt="" />
<i>* Heroku launch app screen where you should configure your store</i>

## Docker

Firstly install docker, on a mac you can use [Homebrew](https://brew.sh) `brew cask install docker` on any other platform just follow [these instructions](https://docs.docker.com/install/).

> Please note that Boost Docker image doesn't come with a PostgreSQL database so you need to have one at hand in order for the system to work.

The basic setup to run Boost using docker could be as follows:

```bash
docker run \
    -e DB_HOST=postgre.example.com \
    -e DB_PASSWORD=MySup3rS3cr£tP4ssword \
    liveui/boost
```

All parameters available are listed on [Custom app configuration](https://github.com/LiveUI/Boost/wiki/Custom-app-configuration) page.

#### Docker on macOS

It is very easy to run Boost from a Docker on macOS. If you have your PostgreSQL database hosted locally you can run something like:

```bash
docker run \
    -e DB_HOST=docker.for.mac.host.internal \
    -e DB_USER=boost \
    -e DB_PASSWORD=aaaaaa \
    -e DB_NAME=boost \
    -p 80:8080 \
    liveui/boost
```

where `docker.for.mac.host.internal` points to the IP address of your host, whatever it is while `-p 80:8080` exposes internal port 8080 (used by Boost) to your port 80. Try `http://localhost/ping` to test.

For the full set of available environmental variables please refer to the [Configuration](https://github.com/LiveUI/Boost/wiki/Custom-app-configuration#environmental-variables).

## Xcode

If you are using a mac and have Xcode installed on your machine, you can clone the repo and do the installation manually. Feel free to skip the installation steps if you have these tools available.

##### 1. Install Homebrew
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

##### 2. Install Vapor Toolbox
```bash
brew tap vapor/homebrew-tap
brew update
brew install vapor
```

##### 3. Clone Boost repo
```bash
git clone git@github.com:LiveUI/Boost.git
```

##### 4. Update all dependencies
```bash
vapor xcode
```
or if you'd like to see what is going on ...
```bash
vapor xcode --verbose
```

##### 5. Open `Boost.xcworkspace` and run `Run` sheme on `My Mac`
   You might also want to check schemes arguments and environmental variables to configure connection to your PostgreSQL database and other parameters needed to run Boost.

> To configure your environmental variables edit Run scheme and see pre-set settings

## Kubernetes

TBD - to be done