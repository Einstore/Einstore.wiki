You can configure in your Vapor 3.0 apps `configure.swift` either using custom environmental variables like here:

```swift
public func configure(_ config: inout Config, _ env: inout Environment, _ services: inout Services) throws {
    var boostConfig = BoostConfig()
    boostConfig.database = DbCore.envConfig(defaultDatabase: "boost")
    try Boost.configure(boostConfig: &boostConfig, &config, &env, &services)
}
```

the environmental variables available to you are:
```
DB_HOST         // Database host (default is localhost)
DB_PORT         // Database port (default is 3306)
DB_USER         // User (default is root)
DB_PASSWORD     // Password (default is nil)
DB_NAME         // Database name
```

or just hardcode the values like here:
```swift
public func configure(_ config: inout Config, _ env: inout Environment, _ services: inout Services) throws {
    var boostConfig = BoostConfig()
    boostConfig.database = DbCore.config(hostname: "localhost", user: "root", password: nil, database: "boost")
    try Boost.configure(boostConfig: &boostConfig, &config, &env, &services)
}
```

You can also enable SQL query logging by setting `DB_LOGGING` environmental variable to `1` or `true`