# Scripting Reference

## Script Objects

### $variables
Gives access to get and set configuration variables.
- **$variables.get(name)** - Returns a variable from the either the local or global configuration. The local 
  configuration is given priority. These values are always returned as strings.
- **$variables.set(name, value)** - Sets a variable and saves it to the local configuration.

### $request
Gives access to the information for the request.

- **$request.contentLength** - Contains the number of bytes for the request payload. This only applies to POST requests.
- **$request.URL** - Contains the full URL for the request. This will include any query parameters.
- **$request.baseURL** - Contains the url for the request without any query parameters.

### $payload
The payload being sent in the request.

- **$payload.get()** - Returns the payload for the request as a string.
- **$payload.set()** - Sets the payload for the request. This is only useful when using a transformation script.

### Response
The response given back from the request.

- **$response.body** - Contains the response data as a string.
- **$response.contentLength** - Contains the length, in bytes, of the response.

## Helper functions

- **$hmac(secret, data)** - Returns an HMAC signature for the given data using the given secret key.


## Example Scripts

### Save a variable from the response

```js
json = JSON.parse($response.body)
$variables.set("name", json.data.name)
```

### Append a value to the request from a variable

```js
json = JSON.parse($payload.get())
json.data.key_secret = $variables.get("secret")
$payload.set(JSON.stringify(json)
```