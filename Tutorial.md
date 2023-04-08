# Cache tutorial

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
- **identifier: any**: The identifier with which the instance will be named in order to be accessible to other scripts (in case you do not give any identifier, a GUID will be assigned as identifier, later we will see how to access another instance without identifier).