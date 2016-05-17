The idea behind Events is the ability to send data, as parameters, to interested Listeners and call them when an Event happen. The Listeners could be a Closure or static Class Method.

To note that the **Events\Dispatcher** does not instantiate a Listener's Class, then the called method is a must to be static.

Its usage is simple; first, we have to register a Listener, adding:

````php
use Event;

// Add a Listener to the Event 'test'.
Event::listen('test', 'App\Events\Test@handle');
```

Where the class **App\Events\Test** is

````php
namespace App\Events;

class Test
{
    public static function handle($message)
    {
        echo $message;
    }
}
```

Then, when is need, we could fire the Event:

````php
// Prepare the Event payload.
$payload = array(
    'Hello, this is an Event!',
);

// Fire the Event 'test'.
Event::fire('test', $payload);
```

The Queued Events is a method to add a number of Events to a Queue, then firing them together, flushing the Queue. E.g

````php
// Queue the Events
Event::queue('test', array('This is the First Event'));
Event::queue('test', array('This is the Second Event'));
Event::queue('test', array('This is the Third Event'));

// Flush the Queue, firing all defined Events
Event::flush('test');
```

The new method **Events\Dispatcher@until** is about firing a Event until first Listener returns a valid and non-null response, which will be returned. Its usage is simple:

````php
$response = Event::until('testing', $payload);

if($response !== null) {
    // Do something with $response
}
```