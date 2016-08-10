# Json-formatted Response

Extending the base functionality, JSONResponse object generates json responses. Basically the entire component is based on this class to generate a proper response using json.

Here is a simple response with no headers and just json content (JSONResponse::CONTENT_JSON). Let's assume it's an API response for account information.

```
// Creating a json response:
$response = new JSONResponse();

// Getting account information
$accountInfo = ['first_name' => 'John', 'last_name' => 'Smith'];

// Adding content to the response and return to the handler
$response->addResponseContent($accountInfo , $key = 'account', $type = JSONResponse::CONTENT_JSON);

// The current output would be something like this:
// {"headers":{},"content":{"account":{"type":"json","payload":{"first_name":"John","last_name":"Smith"}}}}


// We can add more content to the response just by simply calling the same function.
$response->addResponseContent(['locale' => 'el_GR', 'timezone' => 'Europe/Athens'], $key = 'settings', $type = JSONResponse::CONTENT_JSON);

// The current output would be something like this:
// {"headers":{},"content":{"account":{"type":"json","payload":{"first_name":"John","last_name":"Smith"}},"settings":{"type":"json","payload":{"locale":"el_GR","timezone":"Europe/Athens"}}}}
```

The previous example will be handled by the Javascript handler and will get all the necessary information.

## Headers
We can also continue and use the existing functionality to add headers to the response. Headers are there to be used for response information, which can be different from payload. The developer is free to decide what kind of information can go into the headers and what info will go in the content payloads.

Let's add some headers into the response:

```
// Add a api info response
$response->addResponseHeader(['version' => 'v1'], $key = 'api_info', $merge = true);

// The current output would be something like this:
// {"headers":{"api_info":{"version":"v1"}},"content":{"account":{"type":"json","payload":{"first_name":"John","last_name":"Smith"}},"settings":{"type":"json","payload":{"locale":"el_GR","timezone":"Europe/Athens"}}}}
```

## Events
Json response has a special payload type called events (JSONResponse::CONTENT_EVENT). Events are triggerable actions that could be parsed and triggered to the document or the sender. This type of payload is a convention so that it is separated from the rest of the responses.

Events can have a value or just the event name. In this case, the key attribute is just for the response json payload.

Example:

```
// Creating a json response:
$response = new JSONResponse();

// Add an event payload
$response->addEventContent($name = 'page.reload', $value = '', $key = '');

// The new output would be something like this:
// {"headers":{},"content":{"0":{"type":"event","payload":{"name":"page.reload"}}}

// The above example can be caught using jQuery on the document:
$(document).on('page.reload', function(ev) {
    location.reload();
});


// Add an event with a value
$response->addEventContent($name = 'project.reload', $value = '1', $key = '');

// The new output would be something like this:
// {"headers":{},"content":{"0":{"type":"event","payload":{"name":"project.reload","value":"1"}}}

// The above example can be caught using jQuery on the document, and get the project id
$(document).on('page.reload', function(ev, projectId) {
    console.log(projectId);
});
// It will output:
// 1
```