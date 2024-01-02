# Introduction

In Minimus, you can use HTML files or you can use the Pallets Project Jinja2 which is included as a "best of class" template rendering for Python.

You can use other templates and I will cover that as a later cookbook of the project.

## Using an HTML file

You can simply include a fully rendered HTML file as an output.  It is simple with `render_html_file()`

By default, it searches the current directory and the template directories. Extra parameters after the filename are for including extra directories to search.

### example code

```python
from minimus include Minimus, render_html_file

app = Minimus(__name__)

@app.route('/')
def index(env):
    return render_html_file('basic.html')

if __name__ == '__main__':
    app.run()
```

### basic.html

```html
<h1>Basic</h1>
<p>I am a random basic HTML file</p>
<p>No surprises here!</p>
```

# Render a Jinja Template

It is beyond the scope for us to provide an in-depth view of Jinja2 Templating.  You can read more about it here: https://jinja.palletsprojects.com/en/3.1.x/

I will only present the basics of using the templating system and how it interacts with Minimus.

## Using a Template

To use the Jinja Template system, you will need to FIRST include `render_template`.  In general, we will want to include `render_template` at the beginning of the Python file.

```python
from minimus include render_template
```

## Template Rendering
`minimus.render_template(template_name, **context)`

Render a template by name with the given context (the context can be a comma delimited keyword=value pairs)

### Parameters

template_name [str](https://docs.python.org/3/library/stdtypes.html#str) – The name of the template to render.  Minimus will search first the root folder and then the template_dirs to resolve the reference.

context ([Any](https://docs.python.org/3/library/typing.html#typing.Any)) – The variables to make available in the template.

### Return type

[str](https://docs.python.org/3/library/stdtypes.html#str)

The `render_template` is called normally as the last statement as a rendered Response.

To render a template you can use the `render_template()` method. All you have to do is provide the name of the template and the variables you want to pass to the template engine as keyword arguments. Here’s a simple example of how to render a template:

(Don't forget to include the environment variable shown here as `environ`)

```python
from minimus import render_template

@app.route('/hello/')
@app.route('/hello/<name>')
def hello(environ, name=None):
    return render_template('hello.html', name=name)

```

Minimus is similar to Flask and Bottle, by default it will look for templates (unlike Flask) in the `root` folder of the project and then the `templates` folder (similar to Flask).

```html
<title>Minimus Example</title>
{% if name %}
  <h1>Hello {{ name }}!</h1>
{% else %}
  <h1>Hello, World!</h1>
{% endif %}
```

## Advanced Templating in Jinja

Template inheritance is supported with the directive `{% extends 'layout.html' %}` found as the first line in the template.  However... the global variable `g` can only be found in the top level of the template.