# Docs
### Installation
To use this code, make sure you have the following dependencies installed:

Python 3.8 or newer: [www.python.org](https://www.python.org/) <br>
Colorama: ``pip install colorama`` <br><br>
To install Architech, run the following command in your terminal:
``pip install architech``

To import it to your Python script, simply add the following code:
```py
import architech
```

### Getting Started
Multiple sections are included in the Architech package.
If you are new to Architech, this part of the documentation is meant for you.

```py
from architech import start
```

### Functions
- ``name(user_name)``:<br>
Sets the model's name and returns a loading message.<br>
**Example Usage: ``print(start.name('Bob'))``**

- ``hello(user_name, choice)``:<br>
Greets the user based on a predefined choice.<br>
**Example Usage: ``print(start.hello('Bob', 'a1'))``**

### Parameters
- ``user_name`` (str):<br>
The name to set for the model.

- ``choice`` (str):<br>
The greeting choice (a1, a2, or a3).<br>
``a1``: "Hello! How may I help you?"<br>
``a2``: "Hello. How may I assist you today?"<br>
``a3``: "yo. what's up."<br>