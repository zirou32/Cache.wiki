# Cache tutorial
Throughout the tutorial, in the examples we will be assuming that "myData" is your Caché instance, to avoid confusion I do this

## Why is it a good idea to create several cache instances?

I recommend the necessary instances for each type of information you are going to save, for example: Assets, Audios, data in general (for example: booleans, numbers, ect). And this in order to have an order in your data and don't make your table cry with so much information :c

# Create a new instance

```lua
local Cache = require(game:GetService("ReplicatedStorage").Cache) -- I recommend putting it in ReplicatedStorage
                                                                  -- in case you want to access from client and server.
local myCache = Cache.new(true, "someIdentifier")
```

> This method receives 2 parameters: `public: boolean`, `identifier: any`

- **public: boolean (false | true)**: Indicates if your cache instance can be accessed from another script (I do not recommend using it if you are not going to access the data from other scripts, this is for security)
- **identifier: any**: The identifier with which the instance will be named in order to be accessible to other scripts (in case you do not give any identifier, a GUID will be assigned as identifier).

<br><br><br>

# Caching data

when inserting cached data, it will return what you have inserted, so you can save it in a variable to know if it was inserted correctly!

```lua
local data = myCache:Insert("key", "data")
print(data) -- "data"
```

> This method receives 2 parameters: `key: string`, `data: any`

- **key: any**: the identifier with which the stored data can be accessed in the future
- **data: any**: information to cache (it is important that in case you want to add information to the table with the same key, it will not be possible, so in case you want to cache the same information, do it with another key)

<br><br><br>

# Obtaining data in cache

Obviously, if you insert data, there must be some way to get it, so this method helps you with that!

```lua
local data = myCache:Collect("key")
print(data) --> "data"
```

> This method receives 1 parameter: `key: string`

- **key: string | nil**: the identifier with which you stored the data you want to access (you can put nil, or leave it empty to get all the information inside your cache instance) 

<br><br><br>

# Accessing other cache instances

It is important that you know that when you create an instance and you want to make it accessible to other scripts, you need to set the "public" parameter to true, and in case you want to make easier the process of calling another instance from another script, it is recommended that you put a custom identifier, otherwise it will be almost impossible to access it.


```lua
local anotherInstance = Cache.GetPublic("someIdentifier")
anotherInstance:Method()
```

> This method receives 1 parameter: `identifier: string`
- **identifier: string**: the identifier under which you created the instance you want to access

It is important to know that: in case the instance with that identifier is not found, the modulescript will throw an error after trying to find the instance.

## Example

**Script1.lua (main)**
```lua
local PublicCache = Cache.new(true, "Identifier")
PublicCache:Insert("key", "cuteData")
```

**Script2.lua**
```lua
local anotherCache = Cache.GetPublic("Identifier")
local data = anotherCache:Collect("key")
print(data) --> "cuteData"
```

it is important to know that: you can only access other instances in the current context that you are running the script, by this I mean that you can only access another instance if that instance is created from the server and if you are running it from the server, and the same with the client.

# Thank you so much for taking the time to read this!
