To use the Input Facade Class, you can instantiate it with the following **use** command.

This class extends the [[Request]] Class.

````php
use Input;
```

### Input::all()
````php
if (Input::has('username')) {
    $username = Input::get('username');

    // Do something shiny with this variable
}
```
Collects all input data - i.e. $_POST and $_FILES, for a POST Request.

### Input::has($key)
````php
if (Input::has('username')) {
    $username = Input::get('username');
    // Do something shiny with this variable
}
```
Check to see if there is an input key.

### Input::get($key)
````php
$username = Input::get('username');
```
Retrieve the input key and the value associated with that key.