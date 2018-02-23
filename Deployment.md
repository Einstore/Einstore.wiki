[<- Home](https://github.com/LiveUI/Boost/wiki/Boost---Documentation)

#### Heroku

[![Deploy Boost enterprise appstore to heroku](https://camo.githubusercontent.com/c0824806f5221ebb7d25e559568582dd39dd1170/68747470733a2f2f7777772e6865726f6b7563646e2e636f6d2f6465706c6f792f627574746f6e2e706e67)](https://heroku.com/deploy?template=https://github.com/LiveUI/Boost)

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