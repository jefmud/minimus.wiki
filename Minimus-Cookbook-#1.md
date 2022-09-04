Next, we need to add a Python "method" or function to display something on a route. 

### app.add_route( ... )

```
from minimus import Minimus
app = Minimus(__name__)

def hello(environ):
    return "Minimus says hello."

app.add_route('/hello', hello)

if __name__ == '__main__':
    app.run()
```

You must use the environ variable on the method otherwise you will be greeted by a nasty error message.   We're not making use of the `environ` variable yet, but it needs to have a placeholder for now.  We simply return any string, we'll choose, "Minimus says hello".  And a little business logic where we need to inform the app of the route or URL we are going to use... '/hello' and then the name of the function hello that will serve.

And finally, we run our app.
```
$ python app.py
```
We will get a "404" error on the root, but if we use the http://localhost:5000/hello

We get the following output on the browser--

Minimus says hello.