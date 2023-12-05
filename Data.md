# Overview

The Data module is used for storing and editing data that can be shared between modkits allowing them to communicate with each other.

# Functions

## SetData

Used to set Data in a database, use `nil` to use the global database

### Parameters

|Parameter|Type   |
|---------|-------|
|Key      |string |
|Data     |any    |
|Database |string?|

### Example

```lua
BFData:SetData(Health,100,Player)
```