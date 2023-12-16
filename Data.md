# Overview

The Data module is used for storing and editing data that can be shared between modkits allowing them to communicate with each other.

# Functions

## SetData

Use to set Data in a database, use `nil` to use the global database

### Parameters

|Parameter|Type   |
|---------|-------|
|Key      |string |
|Data     |any    |
|Database |string?|

### Example
```lua
BFData:SetData("Health",100,"Player")
```

## NewValue

Set Value in a valuebase, use `nil` to use the global valuebase, Type can be any Roblox value type

### Parameters

|Parameter|Type   |
|---------|-------|
|Key      |string |
|Type     |string |
|Data     |any    |
|Database |string?|

### Example

```lua
BFData:NewValue(Health,Int,100,)
```

## NewDatabase

Create a new Database

### Parameters

|Parameter|Type   |
|---------|-------|
|Name     |string |

### Example

```lua
BFData:NewDatabase("Health")
```

## NewValuebase

Create a new Valuebase

### Parameters

|Parameter|Type   |
|---------|-------|
|Name     |string |

### Example

```lua
BFData:NewValuebase("Health")
```

# Properties

## GlobalData

Returns the Global Database