## Install

install the nuget package with command: 
```
Install-Package MongoDB.Entities
```



## Initialize

first import the package with `using MongoDB.Entities;`

then initialize as below according to the platform you're using.

#### ASP.Net Core (Basic initialization):
add the following inside `ConfigureServices` method of `Startup.cs` file:
```csharp
  services.AddMongoDBEntities("DatabaseName","HostAddress",PortNumber);
```
#### ASP.Net Core (Advanced initialization):
add the following inside `ConfigureServices` method of `Startup.cs` file:
```csharp
  services.AddMongoDBEntities(
      new MongoClientSettings()
      {
        Server = 
            new MongoServerAddress("HostAddress", PortNumber),
        Credential = 
            MongoCredential.CreateCredential("DatabaseName", "UserName", "Password")
       },
       "DatabaseName");
```

#### .Net Core (Basic initialization):
```csharp
  new DB("bookshop");
```

#### .Net Core (Advanced initialization):
```csharp
  new DB(new MongoClientSettings()
  {
      Server = 
          new MongoServerAddress("localhost", 27017),
      Credential = 
          MongoCredential.CreateCredential("bookshop", "username", "password")
  }, "bookshop");
```