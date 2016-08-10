# Html-formatted Response

Extending the existing Json Response, we've created the HTMLResponse object. This object parses a DOMElement and generates a json response that includes html content.

HTMLResponse object should be used for approaches where the html is being generated on the backend and you want to provide an html-ready content. It also provides extra attributes to guide the content to the desired container with options to append or replace the contents.

Below is an example of using a DOMElement and send it through JSONResponse:

```
// Creating an html response:
$response = new HTMLResponse();

// Create a DOMElement, in the simplest form
$element = new DOMElement($name = 'div', $value = 'Element value');

// Adding content to the response and return to the handler
$response->addResponseContent($element, $type = HTMLResponse::CONTENT_HTML, $holder = '.holder_class', $method = HTMLResponse::REPLACE_METHOD, $key = '');

// The generated output of the previous response would be the following:
// {"head":{},"body":{"0":{"type":"html","payload":{"holder":".holder_class","method":"replace","html":"<div>Element value</div>"}}}}
```

In the previous example we can see 2 more attributes, the holder and the method attributes:
* The **holder** attribute is a css selector of the container that will host the provided html.
* The **method** attribute guides the engine to append the content to the container or replace the existing contents.