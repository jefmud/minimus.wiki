You first need the to edit main python file.  We will use `app.py`

## First Program

You should use a suitable editor and edit like so...

```
from minimus import Minimus
app = Minimus(__name__)

app.run()
```

The program will start up and print to the console this...

```
 $ python app.py

  __  __ _       _
 |  \/  (_)     (_)
 | \  / |_ _ __  _ _ __ ___  _   _ ___
 | |\/| | | '_ \| | '_ ` _ \| | | / __|
 | |  | | | | | | | | | | | | |_| \__ \
 |_|  |_|_|_| |_|_|_| |_| |_|\__,_|___/
------------------------------------------
 A Minimal Python Framework
 (C) 2022 Jeff et. al.
 Version 0.0.9rc, (use grant MIT License)
 -----------------------------------------

WSGIREF Serving on 127.0.0.1:5000
```

Now, you can go on a browser and open https://127.0.0.1:5000 and you will see...

```
  __  __ _       _
 |  \/  (_)     (_)
 | \  / |_ _ __  _ _ __ ___  _   _ ___
 | |\/| | | '_ \| | '_ ` _ \| | | / __|
 | |  | | | | | | | | | | | | |_| \__ \
 |_|  |_|_|_| |_|_|_| |_| |_|\__,_|___/
------------------------------------------
 A Minimal Python Framework
 (C) 2022 Jeff et. al. 
 Version 0.0.9rc, (use grant MIT License)
 -----------------------------------------
```