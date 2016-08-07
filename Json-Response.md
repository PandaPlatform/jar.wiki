# Json-formatted Response

Extending the base functionality, JSONResponse object generates json responses. Basically the entire component is based on this class to generate a proper response using json.

Let's move on to the examples.

Creating a simple response with no headers and just content. Let's assume it's an API response for account information.

```
// Creating a json response:
$response = new JSONResponse();

// Getting account information
$accountInfo = ['first_name' => 'John', 'last_name' => 'Smith'];

// Adding content to the response and return to the handler
$response->addResponseContent($accountInfo , $key = 'account', $type = JSONResponse::CONTENT_JSON)
return $response;

// The output would be something like this:
{"headers":{},"content":{"0":{"type":"json","payload":{"account":{"first_name":"John","last_name":"Smith"}}}}}
```