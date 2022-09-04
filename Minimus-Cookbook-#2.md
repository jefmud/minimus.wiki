Minimus Cookbook #2
by The Wandering Hobo on 2022-02-10 06:13:33.095347

The goal of this lesson is to render a template in Minimus.

# How to Render a Template

Minimus will look (by default) for an HTML file in the directory "templates" which is at the same level as your `main.py` or `app.py`.  By default, minimus can also render a template in the same directory as its program file-- but by convention, `templates` is a standard choice.

It can be normal HTML or can be a [Jinja2 template](https://jinja.palletsprojects.com/en/3.0.x/)-- I decided to make the Minimus a little more premium, by making it import the excellent Pallets project Jinja2;  which to me is very exciting since the Jinja2 templating system, in my opinion, is the most flexible and expressive.  It supports "inclusions" as partial templates and can "extend" whole templates.  But I will cover that at a different time.

```
$ mkdir templates
$ cd templates
$ nano hello.html
```

**hello.html**
```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>
     <h1>Hi there</h1>
      <p>Minimus loves using Jinja2!</p>
</body>
</html>
```

Now we are going to go up in the directory structure to our main app.py
```
$ cd ..
$ nano app.py
```

### app.py

```python
from minimus import Minimus, render_template

app = Minimus(__name__)

def hello(env):
    return render_template('hello.html')

app.add_route('/hello', hello)

app.run()
```


Now, finally, let's run Python on our app.py

```bash
$ python app.py
```
 

And of course, it renders the template!  Great stuff.
 

Now... this wouldn't be so interesting except we can send information out to the template.  To render a variable at the template level we have to reference it.  We use this: `{{title}}` to reference the title and interestingly, Jinja2 has converted the dictionary object to a regular Python object!

For example: `{{ person.name }}` to see the person's name and `{{ person.age }}` to see their age, and so on.

We'll start by modifying the template:

```
$ nano templates/hello.html
```

**templates/hello.html**

```html
<!DOCTYPE html>
<html>
<head>
</head>
<body>
   <h1>Hi there {{ title }}</h1>
   <p>Name: {{ person.name }}</p>
   <p>Age: {{ person.age }}</p>
   <p>Location: {{ person.location }}</p>
</body>
</html>
```

Now we are going to modify our program some--notice especially how we send variable name and value.  This is a bit different from Django, which sends the request, and a "context".

`render_template('hello.html', title=my_title, person=my_person)`

```
$ nano app.py
```

**app.py**

```python
from minimus import Minimus, render_template
app = Minimus(__name__)

def hello(env):
    my_title = "Master Designer"
    my_person = {"name": "Shira Shaux", "age": "29", "location": "Brisbane, AUS" }
    return render_template('hello.html', title=my_title, person=my_person)

app.add_route('/hello', hello)
app.run()
```

Done with the edits!  We are going to use Python to run app.py

```
$ python app.py
```

So that renders the output and the data sent to the template.