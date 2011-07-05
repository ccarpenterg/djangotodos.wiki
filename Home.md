![Backbone.js](http://documentcloud.github.com/backbone/docs/images/backbone.png) ![Django](http://farm6.static.flickr.com/5318/5905914879_a605d09266_d.jpg)

***

This is the first time I use Django so I wanted to develop some small app. Previously I had created a backend for the Backbone.js todos example upon Google App Engine so I decided to do the same thing but with Django.

The main task is to develop a RESTful handler to support the [Backbone.js RESTful JSON interface](http://documentcloud.github.com/backbone/#Sync).

From the Backbone.js documentation:

- **read   -> GET** /collection[/id]
- **create -> POST** /collection
- **update -> PUT** /collection/id
- **delete -> DELETE** /collection/id