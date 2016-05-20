The **Core/Request** class is used for detecting the type of request and retrieving the request.

````php
Request::getMethod()
```
Returns either GET or POST, depending if a $_GET request or a $_POST request has happened.
````php
Request::getIpAddress()
```
Returns the client's IP Address.
````php
Request::post($key)
```
Returns the post key.
````php
Request::get($key)
```
Returns the get key.
````php
Request::server($key)
```
Returns the server key.
````php
Request::headers($key)
```
Returns the HTTP Request Headers key.
````php
Request::files($key)
```
Returns the file key.
````php
Request::put($key)
```
Returns the put key.
````php
Request::isAjax()
```
Detect if the request is a ajax request.
````php
Request::isPost()
```
Detect if the request is a post request.
````php
Request::isGet()
```
Detect if the request is a get request.
````php
Request::isHead()
```
Detect if the request is a head request.
````php
Request::isPut()
```
Detect if the request is a put request.
````php
Request::isDelete()
```
Detect if the request is a delete request.
````php
Request::isOptions()
```
Detect if the request is an options request.