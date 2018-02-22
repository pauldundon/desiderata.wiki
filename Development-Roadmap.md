# Proof of Concept

The initial focus for development is to reach a proof-of-concept stage. This means that we will be able to build a small but useful application in a distinctive way, that is, using metadata and generic client code rather than client code which is specific to that application.

The proof of concept will have three components:

1. A server which stores desiderata and metadata, and serves these in a coherent way
2. A client application for managing metadata (the "editor application")
3. A client application for browsing desiderata and transforming them into resources (the "resource factory application")

Ultimately, (2) should be a case of (3), but for this first stage we will adopt a simpler approach and engineer (2) as a more traditional, closely coupled client.

## Server Development

### Port to Node.js
Port the existing server (written in VB.Net) to Node.js. There are two reasons for this: first, it will (hopefully) make the project accessible to a wider range of developers. Second, it will establish ECMAScript as a single language for use across the project. This is particularly helpful if some of the assets needed to transform particular desiderata to resources (for example, adding derived attributes such as totals) are best expressed as ECMAS functions.

### Add proper support for media types
The server should support storage of any media type, and provide special processing only for JSON documents.

### Add support for static files
The resource factory application will be made up from static files, so the server must be able to access these and serve them to the client.

### Serve the resource factory application
If the client makes a request for a JSON desideratum in text/html format, we treat this as a request to supply the resource factory application

### Link to collections from /
A GET of / should advertise available collections using Link headers

## Types

### Complete Schema Inference work
JSON Schemas are created when JSON documents are uploaded, based on a simple inference algorithm. Update this so that when we upload a document, we can decide how, eg, new and missing fields are handled.

### Support flagging of "root" collections
Provide a mechanism to decide whether a collection appears in those linked to from /

## Editor Application

### Schema editor
Provide a way to upload document instances, thus creating collections, and view and edit the inferred schemas.

## Resource Factory Application

### Root browsing
Handle requests for / by showing a list of root collections, based on Link headers

### Scaffold UI
Provide a way to list collections and perform CRUD operations on documents where (a) the available fields are determined by schema data and (crucially) (b) the links between the root page and the pages involved are driven from metadata rather than any knowledge of the function of those pages.



