![Backbone.js](http://documentcloud.github.com/backbone/docs/images/backbone.png) ![Django](http://upload.wikimedia.org/wikipedia/commons/7/75/Django_logo.svg)

***

This is the first time I use Django so I wanted to develop a small app to know the framework. [Previously](https://github.com/ccarpenterg/todolist/wiki) I had created a backend for the [Backbone.js todos example](http://documentcloud.github.com/backbone/docs/todos.html) upon Google App Engine so I decided to do the same thing but with Django.

The main task is to develop a RESTful handler to support the [Backbone.js RESTful JSON interface](http://documentcloud.github.com/backbone/#Sync).

From the Backbone.js documentation:

- **read   -> GET** /collection[/id]
- **create -> POST** /collection
- **update -> PUT** /collection/id
- **delete -> DELETE** /collection/id

But in the case of Django there's no way to directly implement a function to handle the corresponding HTTP method (or perhaps I couldn't find one). So in order to avoid too many if's I've created a dictionary (methods) with the HTTP methods (key) and the corresponding function (value). When the restful function is called it returns the corresponding function by getting one of the dictionary values with [request.method](https://docs.djangoproject.com/en/1.1/ref/request-response/#django.http.HttpRequest.method) as the key.

```python
    def get(request, item_id):
        ...

    def post(request, item_id):
        ...

    def put(request, item_id):
        ...

    def delete(request, item_id):
        ...

    methods = {
           'GET': get,
           'POST': post,
           'PUT': put,
           'DELETE': delete
             }

    def restful(request, item_id):
        return methods[request.method](request, item_id)
```

In order to point the collection to the Django app I've removed the backbone-localstorage.js file dependency and mapped the collection to the url ```/todos```:

```js
window.TodoList = Backbone.Collection.extend({

    // Reference to this collection's model.
    model: Todo,

    // Save all of the todo items under the `"todos"` namespace.
    //localStorage: new Store("todos"),

    url: '/todos',
```

Then I mapped the url to the restful function:

```python
urlpatterns = patterns('',
    (r'^$', 'items.views.index'),
    (r'^todos\/?(?P<item_id>\d*)$', 'items.views.restful'),
    (r'^static/(?P<path>.*)$', 'django.views.static.serve',
                            {'document_root': '/home/django/todos/items/static/'}),
    (r'^admin/', include(admin.site.urls)),
)
```

I've created the database structures with the Models api (you have to run the syncdb command):

```python
class TodoList(models.Model):
    createdon = models.DateTimeField(auto_now_add=True)

class Todo(models.Model):
    todolist = models.ForeignKey(TodoList)
    order    = models.IntegerField()
    content  = models.CharField(max_length=256)
    done     = models.BooleanField()

    def toDict(self):
	todo = {
	    'id': self.id,
	    'order': self.order,
	    'content': self.content,
	    'done': self.done
	    }
	return todo
```

A persistent cookie is set and the TodoList's key is used as the value. So the user can only access her todos and can view them in the future :

```python
def index(request):
    response = HttpResponse()
    if 'todos' not in request.COOKIES:
	todolist = TodoList()
	todolist.save()
	cookie = Cookie.SimpleCookie()
	cookie['todos'] = todolist.id
	cookie['todos']['expires'] = datetime(2014, 1, 1).strftime('%a, %d %b %Y %H:%M:%S')
	cookie['todos']['path'] ='/'
	response['Set-Cookie'] = cookie['todos'].OutputString()
    template = loader.get_template('index.html')
    context = Context({'x': 'x'})
    response.write(template.render(context))
    return response
```

Backbone.js is a frontend JavaScript framework meant for building complex applications. It provides a Model/View pattern for organizing code. <a href="http://javascripttrainingcourses.com/JS/BackboneJS-Training" title="Backbone.JS Training in Chennai">Backbone.JS Training in Chennai</a>