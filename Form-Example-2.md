Here's some sample code for using Python Flask to create a web application that includes a form route and processing:

```
from flask import Flask, request, render_template, redirect, url_for
app = Flask(__name__)

@app.route("/")
def index(env):
    return render_template("index.html")

@app.route("/form", methods=["GET", "POST"])
def form(env):
    if request.method == "POST":
        # get the named fields from our form
        fields = parse_formvars(environ)
        name = fields.get('name')
        email = fields.get('email')
        message = fields.get('message')
        # Do something with the submitted data (e.g. save it to a database, send an email, etc.)
        return redirect(url_for("thankyou"))
    else:
        return render_template("form.html")

@app.route("/thankyou")
def thankyou(env):
    return render_template("thankyou.html")

if __name__ == "__main__":
    app.run()
```

Here's how this works:

The Flask function creates a new instance of the Flask application object. In this case, __name__ refers to the current module (formroutes), so we assign formroutes as the application name. This means that any URL routing requests will go through this instance of Flask.
We define two different Flask routes. The first one, at /, renders the index.html template whenever someone visits the root page of our website. The second one, at /form, is where our form lives. If someone submits the form by clicking on the submit button, the GET or POST method will call the form() function to handle the submission. Note that we use the request.form attribute to access the form data, which should contain key-value pairs for each input element in the form. For example, request.form["name"] returns the value entered into the name input field.
After processing the submitted data, we redirect the user to /thankyou. The redirect function takes a string argument representing the endpoint to navigate to, and adds appropriate HTTP headers to ensure that the browser loads the correct HTML file.
Finally, we run the Flask application using the app.run() function.