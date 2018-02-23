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

## Installation process

	- Info about Docker 
		- Docker compose
		- Configuring your own database
	- Installing from repo
		- Install pre-requisites using an install script from github.com
		- Manually
			- Installing Swift
			- Installing Java
			- Installing Python (if we don’t convert .py to swift)
			- Installing MySQL
	- Embedding boost in your Swift server app

#### Docker

```bash
docker run -d -p 8080:8080 --name appstore liveui/boost
```

#### macOS

```bash
#brew install mysql
#brew install python
#brew install java
brew install boost
```

#### Ubuntu 16.04 LTS

```bash
#brew install mysql
#brew install python
#brew install java
brew install boost
```