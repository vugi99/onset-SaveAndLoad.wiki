## SaveAndLoad need to be Loaded BEFORE your package and imported in your script with
```
local SAL = ImportPackage("SaveAndLoad")
```

## Everything that you do with this package can be changed or used in other servers so be carefull that the value returned is intended and DON'T STORE DATA LIKE MONEY ...

### StoreIntValue(key, value)
* key : The key (string) to get the value later
* value : the value to store (int)
#### Returns true on success, false on error

### GetIntValue(key)
* key : The key (string) to get the value
#### Returns the value stored on success, false on error or if not any value is stored with this key

### StoreStringValue(key, value)
* key : The key (string) to get the value later
* value : the value to store (string)
#### Returns true on success, false on error

### GetStringValue(key)
* key : The key (string) to get the value
#### Returns the value stored on success, false on error or if not any value is stored with this key

### StoreFloatValue(key, value)
* key : The key (string) to get the value later
* value : the value to store (float)
#### Returns true on success, false on error

### GetFloatValue(key)
* key : The key (string) to get the value
#### Returns the value stored on success, false on error or if not any value is stored with this key

### StoreBoolValue(key, value)
* key : The key (string) to get the value later
* value : the value to store (bool)
#### Returns true on success, false on error

### GetBoolValue(key)
* key : The key (string) to get the value
#### Returns the value stored on success, nil on error or if not any value is stored with this key