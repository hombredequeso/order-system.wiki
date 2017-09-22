There are a couple of examples of RESTful API's in the project.

## Event Bus API
Event Bus API resources are json documents containing a list of domain messages, and a header which includes various links potentially including "next" and "prev" links. It is these links that give the resources their HATEOS (Hypermedia-as-the-engine-of-state) nature. 
See:
* run project up and using the 'carrier-pidgin: bus api' Postman library perform "GET http://localhost:8080/teststream". Note that the resultant resource (json document) provides a "prev" link to get to the domain events previous to this, the last set of domain events.

* in event-bus-api: class TransportMessage

## Order API
The order-api is a RESTful API, although it would not be fair to call it entirely complete. Maybe, RESTful where it has been implemented is a more precise statement. 
The hypermedia specification used is called [Siren](https://github.com/kevinswiber/siren).
For an example:
*  run the project up and using the 'carrier-pidgin: order-api(order domain)' Postman library perform "POST http://localhost:8081/order". The response contains the newly created order, with actions specified as links to perform operations on the order.

