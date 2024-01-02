# Minimus Sessions

Sessions are implemented in Minimus.  The Session is a simple object that keeps track of the status of a session.  Examples of data kept in a session is user_name, is_authenticated, etc.

A session is  declared through a session object that is imported from the app object.  This session has all the defaults (recommended for general usage).

```python
from minimus import Minimus, Session

app = Minimus(__name__)

session = Session(app)
```

The Session object has a few parameters associated with it:

  app - the flask app object
  sessions_dir - the directory to store the sessions in (defaults to './sessions')
  cookie_name - the name of the cookie to identify the session (defaults to 'msession')
  mode - the mode of the session storage, 'memory' or 'file' (defaults to 'memory')
  days - the number of days to keep the session in memory (defaults to 30)

As you will note, you can set up difference directory, the name of the session cookie that is stored, the mode can be 'memory' and it will be only stored during the current run of the program or 'file' keeps the session data persistent for different runs.  The Session does NOT have automatic clean-up in this version, so use 'file' only if you have a strategy for throwing away sessions that are uneeded.

## Basic Setup Usage

The session can be setup like below.

```python
from minimus import Minimus, Session

app = Minimus(__name__)
session = Session(app, sessions_dir='./sessions', cookie_name='msession', mode='memory', days=2)
```


### Example usage

At the top of your `app.py` file include the line

```    
session = Session(app)
```

Then in each view function, include the code.  This one "connects" the session and then writes the 'user' as 'Jimi Hendrix' and then writes his age to be 27 years old.

```python
@app.route('/some-route')
def some_func():
     session.connect()
     session.data['user'] = 'Jimi Hendrix'
     session.data['age'] = '27'
     # note that when 'file' mode is used
     # it is not saved until session.save() is called
     # and is optional (inert) if you are using 'memory' mode
     session.save()
```

You can also write the session so it is available to any view function by including it in the special `before_request` hook.  You have the power to decide this. **NOTE:** you MUST include parenthesis after the hooks `@app.before_request()` and ``@app.after_request()`

```python
app = Minimus(__name__)
session = Session(app)

@app.before_request()
def run_before_each_request(env):
    session.connect()
    if session.data['is_authenticated']:
        session.user['user'] = 'some_user'

@app.after_request()
def run_after_each_request(env):
    session.save() # saves the session data
```