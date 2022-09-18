# Settings File

A few special settings are configured in a `settings.structure` file, the first time structure runs this file will be generated. 

If you followed the basic installation instructions, the location of the settings file will be `Structure\Structure\bin\Debug\net6.0\settings.structure`.

## Options
### - **`SavePath`**
This is the only important setting. This points to the directory you want your progress to be loaded/saved from. 

> Must be an existing, absolute path.

### - **`EnableWebServer`**
Whether or not to enable the webserver. This will allow remotely accessing structure through a web page or an API. 

If enabled, Must provide a `Hostname`. 

> Can be `true` or `false`. 

### - **`Hostname`**
The host name of this server. Used if `EnableWebServer` is set to `true`.

> Can be `null` or `[valid_host_name]`. 

### - **`EnableClient`**

Whether or not to enable the client. Enabling this makes structure connect to a server using the provided `ServerHostname` and control it via the API. This bypasses the local `SavePath` because the data is written on the server. 

> Can be `true` or `false`. 

### - **`ServerHostname`**
The `Hostname` of the server to connect to. Used if `EnableClient` is set to true`

> Can be `null` or `[valid_host_name]`. 

### - **`EnableDebugging`**
Whether or not to enable debugging mode. Everything will work normally but new inputs will not be saved.

> Can be `true` or `false`. 

## Format
```json
{
  "SavePath": "Structure\\Structure\\bin\\Debug\\net6.0\\Save\\",
  "EnableWebServer": false,
  "EnableClient": false,
  "Hostname": null,
  "ServerHostname": null,
  "EnableDebugging": false
}
```