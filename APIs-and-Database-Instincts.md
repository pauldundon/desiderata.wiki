The core use case for REST is working with HTML documents; this is basically what the web is designed to do. Documents are big and messy and complicated, but you can make them as big and messy and complicated as you want, and the web still works. Documents offer many advantages as a means of storing data, but they have the disadvantage that it is difficult to use the data in them in any way other than the way the author intended; automated extraction of data for use in some other way is difficult and fragile. To discover how many women in Sri Lanka work in construction, I have to download the whole survey of employment in the far east, find the relevant table and most likely, read it myself and copy the figures by hand.

Documents are not the only way we think about information. We also think about records and forms. This happens when we have data which is formally identical but differs in content. In a world of pen and paper, this expresses itself in the order form, the invoice and the card index. In the digital world, we see this most often as the (SQL) database. 

Best practices for using databases evolved when computation was expensive: even quite modest datasets could swamp the available hardware. This means that our instincts about writing code that uses a database are led by efficiency concerns. We normalise data so that updates run more quickly and reliably; we use joins so that normalised data can be read more quickly. Everything is geared to do just the reading and writing we have to do, to minimise the load on hard drive, processor and network connection.

This fits nicely with a record-based conception of data. If we want to discover how many women in Sri Lanka work in construction, we ask the server how many women in Sri Lanka work in construction, and we receive our answer.

Exposing an API on a website, rather than a set of big, messy, complicated documents, looks like a useful exercise because it allows us to use the information available in ways that were not anticipated by the author of those documents (or, to put it another way, the custodian of the data, or the owner of the website). We can ask specific questions and get specific answers. From an engineering perspective, we are back on secure and familiar territory. We no longer have to think about documents and can instead think about records, and this means we are led once again by concerns of efficiency.

There is no particular justification for this. Our principal approach to the computing performance is no longer the way we write our application code but rather the way we use hardware and the way we re-use results. When things run slow, we add another node or introduce a cache. These are things we can do without disruption to our application, a proper separation of concerns which leaves developers focused on domain problems and leaves the question of performance in the hands of those who can worry about it full time.

The instinct to engineer around concerns of efficiency tempts us to construct APIs which are in effect SQL queries over HTTP. The characteristics of REST - moving large, self-contained hypermedia objects around the web - are lost. As an example of this, consider the following use case. We have a list of contacts in our database and each one has a photograph. We want to render the first ten contacts in a grid, and we are writing the code in PHP so all the rendering is done on the server. We might plausibly end up with something like:

```html
<div class="contact-table">
    <div class="contact-row">
        ...
        <img src="contacts/image1.png">
        ...
    </div>
    <div class="contact-row">
        ...
        <img src="contacts/image2.png">
        ...
    </div>
    ...
</div>
```

There's nothing exciting or problematic here. If we were using an API and rendering this list on the client, we might expect JSON something like the following:

```
{"contacts":
    [
        {..., image='contacts/image1.png', ...},
        {..., image='contacts/image2.png', ...},
        ...
    ]
}
```
We could, however, do something different. Going back to the PHP scenario, we might render html like this:

```html
<div class="contact-table">
    <div class="contact-row">
        ...
        <img src="data:image/png;87AFHGD...">
        ...
    </div>
    <div class="contact-row">
        ...
        <img src="data:image/png;SSFJHD9...">
        ...
    </div>
    ...
</div>
```

The difference here is that there is no need for the client to download the images; everything is sent in a single network transaction. Yet, it would never occur to us to do this - we expect that the client will dereference the links in the first example, and it doesn't bother us that this will necessitate lots of trips across the network.

Consider, though an analogous situation in which we have a queue of customer queries. Each underlying record contains a customer ID but we want our list to show the customer's email:

```html
<div class='message-list'>
    <div class='message'>
        ...
        <div>daphne@scooby.com</div>
        ...
    </div>
    <div class='message'>
        ...
        <div>freddy@scooby.com</div>
        ...
    </div>
</div>
```
How should we structure the JSON in the API case? If we are consistent with the image case, then we say that the customer record is a separate resource, like the image; that we link to that resource from the message list, like the image is linked from the contact; and that it's up to the browser to resolve these links. Our JSON would look like the following:

```
{"messages":
    [
        {contact: 'contacts/daphne', ...},
        {contact: 'contacts/freddy', ...},
        ...
    ]
}
```

We would then have code to recover the contact resources and use the email from them. However, we are tempted, because we are thinking in terms of records and therefore worrying about efficiency, to have JSON like the following:

```
{"messages":
    [
        {contactEmail: 'daphne@scooby.com', ...},
        {contactEmail:'freddy@scooby.com', ...},
        ...
    ]
}
```

This optimisation makes work for us on the server, which is bad, but it also means that there are now two places in the data that comes from the API that contain the contact email, which is worse. If we recover a single message, we now expect it to contain the contact email; and that raises questions about what happens if we try to update that field. Does it find a new contact? Return an error status? Change the email address on the existing contact? None of these is difficult to do, and all of them make sense in some respect, but it's another design decision and another level of complication in our code.

In designing a REST API, we do in general want to get data in a record-like way because it is this which allows us to repurpose the data. On the other hand, we want to stay true to REST and hypermedia principles. It turns out, I think, that this is actually very difficult, because our use of a hypermedia resource is still somewhat constrained by the intent of its author. However, it will help us overcome these difficulties if we avoid the sort of optimisation which we are led into by inappropriate, database-centric thinking.


