# Introduction to Message Flashing

0.0.9 releases support for message flashing.  Message flashing is an easy way to inform your user of a state change or notification.

## Theory
Use `minimus.flash(message, alert_str)`, and the user will be alerted at the **next template call** with `get_flashed_messages()` returning a list of messages and alerts.

In the template, you include Jina2 syntax similar to this to receive the messages.

```html
{% set messages = get_flashed_messages() %}
{% for message, alert in messages %}
    <font color="{{alert}}">{{ message }}</font>
    <hr>
{% endfor %}
```

## Example of Usage

Look for `flash("User {} is logged in".format(username), "green")`

See the example below!


```python
from minimus import (Minimus, flash, ClassView, redirect, render_template, Session, parse_formvars)

app = Minimus(__name__)
session = Session(app)

@app.route('/')
def index_view(env):
    return render_template("simple_index.html")

# fake users
users = [
    {'username':'test1', 'password':'$ecret1'},
    {'username':'test2', 'password':'$ecret2'}
]

@app.route('/login', methods=['GET','POST'])
class LoginHandler(ClassView):
    def get(self, env):
        return render_template('simple_login.html')
    
    def post(self, env):
        fields = parse_formvars(env)
        username = fields['username']
        password = fields['password']
        for user in users:
            if username == user['username'] and password == user['password']:
                session.connect()
                session.data['username'] = username
                session.data['authenticated'] = True
                session.save()
                flash("User {} is logged in".format(username), "green")
                return redirect('/')
        else:
            flash('Wrong username or password.', "red")
            return redirect('/login')
    
@app.route('/logout')
def logout_view(env):
    flash("You are logged out!", "blue")
    session.clear()
    session.save()
    return redirect("/")

if __name__ == '__main__':
    app.run()
```

Simple index (simple_index.html)

```html
<h1>Hello</h1>
<a href="/login">Login</a><br>
<a href="/logout">Logout</a><br>
<hr>
{% set messages = get_flashed_messages() %}
{% for message, alert in messages %}
    <font color="{{alert}}">{{ message }}</font>
    <hr>
{% endfor %}
```
Simple Login (simple_login.html)

```html
<h1>Login</h1>
<hr>
<form method="POST">
    <h3>Username</h3>
    <input type="text" name="username">
    <h3>Password</h3>
    <input type="password" name="password"><br>
    <br>
    <input type="submit">
</form>
<hr>
{% set messages = get_flashed_messages() %}
{% for message, alert in messages %}
    <font color="{{alert}}">{{ message }}</font>
    <hr>
{% endfor %}
```

Personally, I like Bulma and the template inclusion of Jinja2 and a little bit of JavaScript.

`{% include 'flash.html' %}`

flash.html

```html
<!-- Bulma alert include -->
{% set messages = get_flashed_messages() %}
{% for message, alert in messages %}
<div class="notification {{alert}}">
    <button class="delete"></button>
    {{ message }}
</div>
{% endfor %}

<script>
document.addEventListener('DOMContentLoaded', () => {
  (document.querySelectorAll('.notification .delete') || []).forEach(($delete) => {
    const $notification = $delete.parentNode;

    $delete.addEventListener('click', () => {
      $notification.parentNode.removeChild($notification);
    });
  });
});
</script>
```