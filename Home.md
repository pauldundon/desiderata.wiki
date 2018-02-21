## The big idea

Use rich, but easily comprehensible, metadata schemes to generate applications in HTML and Javascript, based on REST and Hypermedia. This will allow very rapid iteration of prototypes with revisions possible in minutes or hours rather than hours or days.

### A bit more detail

In a thin client application, all the application's characteristic logic resides on the server; data and control instructions flow across the wire. In a fat client application, much of the characteristic logic resides on the client, and only data flows across the wire. We might say that in the first case the "smarts" are on the server and in the second, the "smarts" are on the client.

In a REST Hypermedia application, what flows across the wire is a hypermedia resource. This includes both data, and the means to manipulate that data. The "smarts" reside in the resource; they flow across the wire with the data. This is very like a thin client application, but with a different emphasis. With a thin client, the client is under direct control of the server, while with REST we focus on building resources which the server can simply hand off to some client "out there" without worrying about what happens next.

If we write an application that deals in customers and products and orders, the resources are likely to include things which are not customers or products or orders - menus, images, help files, copyright notices and the like. And different parts of our application will focus on different parts of the data we are interested in. A customer's view of our catalogue will not include the price we pay the supplier. This means we need to draw a distinction between resources - the things that flow across the wire - and _desiderata_, the things our users are actually interested in. Desiderata are, in a trivial sense, resources, in that we can flow them across the wire (as a typical REST API will do) but they are not typically very satisfactory ones.

Desiderata are related to one another - customers have orders, orders have products - and an application is naturally built around these relationships. Using JSON Schema, and JSON Hyperschema, we can express these relationships, and express them in the generic sort of way that is useful in building hypermedia resources, that is, to serve desiderata not merely as data but as resources our users can interact with. These aren't sufficient (there is more involved in building a useful resource) but they offer an excellent start. 

Being able to represent the connections between desiderata means that we can regard a server which holds them as holding a desideratum _graph_ which we can interrogate in various ways, building more or less detailed "slices" containing information we want to work with at different points in our application. In other words, we can say that our application's resources are views of slices of a desideratum graph which enable particular interactions.

Overall, building a resource from desiderata involves a number of considerations:

1. Combining related desiderata so that these can be worked with as a single unit, eg, showing customer details with an order history
2. Providing links to less obviously related desiderata (eg a supplier website) and suppressing others
3. Specifying the way(s) in which the desiderata can be manipulated
4. Specifying a presentation for the desiderata (layout, styling)

The aims of this project, then, are:

1. Provide a server which stores typed collections of JSON documents, and serves these with links to rich metadata
2. Provide a generic client application which allows rapid creation of document types and rapid manipulation of that metadata
3. Provide code to support client- or server-side transformations (with the question of location TBC) which create applications by building hypermedia resources based on this metadata.



