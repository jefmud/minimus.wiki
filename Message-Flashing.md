Message Flashing

0.0.9 releases support for message flashing.  Message flashing is an easy way to inform your user of a state change or notification.

from minimus import Minimus, flash

app = Minimus(__name__)

@app.route('/')
def index_view(env):
    return """Minimus says hello.<br><a href="/login">Login</a>"""

@app.route('/login', methods=['GET','POST'])
def login_view(env)