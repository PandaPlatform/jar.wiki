# Welcome to the Panda Framework, Jar component wiki!

This wiki will act as a simple documentation for using Panda's Jar component to your projects.

Panda Jar component was created to enable a global format of all asynchronous responses (jar = json asynchronous response) towards the client who is calling an api.

Every Jar response is based on an abstract AsyncResponse object which extends Response from the Symfony component, so it can be used safely by all the frameworks that are following this methodology and are already using somfony requests and responses.