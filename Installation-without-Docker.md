# API
* Install [Homebrew](https://brew.sh)
* Install Xcode
* Install [PostgreSQL](https://www.postgresql.org/download/macosx/) (9.4 or newer)
* Clone [the repository](https://github.com/LiveUI/Boost)
* Install [Vapor](https://vapor.codes) and GD utility:
   * `brew tap vapor/tap`  
   * `brew install vapor/tap/vapor`
   * `brew install gd`
* Create project file for Xcode:
   * Execute this in the project root folder: `vapor xcode`
* Open the project in Xcode
* Prepare the database
   * Create empty PostgreSQL database `boost`, username `boost`, password `aaaaaa`
   * OR: prepare empty database anywhere and configure the connection in the JSON config file by copying content from `/config.default.json` into new file and insert the path to this file into `CONFIG_PATH` environment variable
* Build and run the Run scheme in xcode
* Open browser with [http://localhost:8080] and you should see a JSON message
* Download and install [Postman](https://www.getpostman.com)
* Open (=Import) the JSONs from the files in the `/Other/Postman` folder with Postman app
* In Postman, switch to Boost 2.0 environment and try the connection by firing „Ping“ request
* you should get „pong“ JSON back
* Fire the „Install“ request once to create default user `core@liveui.io`, you will get the password as the response to this request
* If you want to install demo data, fire the „Demo“ endpoint once as well

# Admin
* Clone the [boost admin repository]()
* Install yarn: `npm install -g yarn`
* Open the terminal in the root folder of the boost admin project
* Install libraries with: `yarn install`
* Create config file by copying `/src/connector/Config.sample.ts` to `/src/connector/Config.sample`
* Run the dev server with: `yarn start` and open the browser with [[http://localhost:3000]]
* OR: build the code with `yarn build` and run the server with `yarn serve` and open [[http://localhost:5000]]
