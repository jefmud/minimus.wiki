# Introduction

It is beyond the scope for us to provide an in-depth view of Jinja2 Templating.  You can read more about it here: https://jinja.palletsprojects.com/en/3.1.x/

I will only present the basics of using the templating system and how it interacts with Minimus.

## Using a Template

To use the Jinja Template system, you will need to FIRST include `render_template` or `render_html_file` depending on your use case.  In general, we will want to include `render_template` at the beginning of the Python file.

```python
from minimus include render_template
```