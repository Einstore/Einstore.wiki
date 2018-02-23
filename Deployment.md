<a href="https://github.com/LiveUI/Boost/wiki/Boost---Documentation" title=""><img src="https://github.com/LiveUI/Boost/raw/master/Other/Images/back.png" alt="" height="32" /></a>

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

The basic setup to run Boost using docker could be as follows:

```bash
docker run -e DB_HOST=postgre.example.com -e DB_PASSWORD=MySup3rS3cr£tP4ssword liveui/boost
```

All parameters available are listed on [Custom app configuration](https://github.com/LiveUI/Boost/wiki/Custom-app-configuration) page.


#### Ubuntu 16.04 LTS & Swift

```bash
#brew install mysql
#brew install python
#brew install java
brew install boost
```