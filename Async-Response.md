# Asynchronous Structured Response

The base response object consists of a list of headers and a list of content objects. The AsyncRespone base object offers an interface for adding headers and content. 

However, it doesn't generate the response output. The output can be json (which is also the purpose of this component) but can also be something else, like xml.