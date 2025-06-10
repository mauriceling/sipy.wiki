SiPy is designed with extensibility at its core, and plugins are the primary mechanism to introduce new functionality. Whether you want to integrate an API, wrap a third-party Python package, or introduce a utility function, developing a plugin is straightforward and powerful.

This guide walks you through the steps of creating a SiPy plugin.

---

## 📦 Plugin Architecture

A plugin in SiPy is simply a Python module placed in the `sipy_plugins/` directory. Each plugin typically contains:

- A **`PLUGIN_META` dictionary** to define metadata.
- One or more **functions** that implement the actual functionality.
- Optional: Dependency checking, command-line arguments parsing, etc.

---

## 📁 Plugin File Structure

Example:
~~~
sipy_plugins/
├── __init__.py
├── joke.py          # Plugin 1: Joke via API
├── quote.py         # Plugin 2: Quote via API
└── pingouin.py      # Plugin 3: Statistical tools via Pingouin
~~~

Each file defines a *self-contained plugin*. You can dynamically enable/disable plugins by managing their presence or modifying the loader.

---

## 🧩 Basic Plugin Template

Here's a minimal template to get you started:

~~~python
# myplugin.py

PLUGIN_META = {
    "name": "myplugin",
    "description": "Describe your plugin here",
    "author": "Your Name",
    "version": "0.1.0"
}

def my_command(args):
    """Example command that prints the arguments."""
    print("You passed:", args)
~~~

To enable this plugin:
1. Save it as `sipy_plugins/myplugin.py`.
2. The plugin will be auto-discovered if your plugin loader scans the `sipy_plugins` folder.

---

## 🚀 Adding Real Functionality

### 1. Internet-based Plugin (API Call)

Take inspiration from [`joke.py`](https://github.com/mauriceling/sipy/blob/main/sipy_plugins/joke.py):

~~~python
import requests

PLUGIN_META = {
    "name": "joke",
    "description": "Get a random joke from JokeAPI",
    "author": "Maurice Ling",
    "version": "0.1"
}

def joke(args):
    res = requests.get("https://v2.jokeapi.dev/joke/Any")
    if res.ok:
        joke_data = res.json()
        if joke_data.get("type") == "single":
            print(joke_data.get("joke"))
        else:
            print(joke_data.get("setup"))
            print(joke_data.get("delivery"))
    else:
        print("Failed to fetch joke.")
~~~

---

### 2. Quote Plugin

Inspired by [`quote.py`](https://github.com/mauriceling/sipy/blob/main/sipy_plugins/quote.py):

- Uses the [ZenQuotes API](https://zenquotes.io/) to fetch motivational quotes.
- Demonstrates clean API handling with fallback on failure.

---

### 3. Wrapping Existing Libraries

See [`pingouin.py`](https://github.com/mauriceling/sipy/blob/main/sipy_plugins/pingouin.py) for an example of exposing third-party functionality.

This plugin wraps functions from the [Pingouin](https://pingouin-stats.org/) library:

~~~python
from pingouin import ttest, anova, pairwise_tests
import pandas as pd

PLUGIN_META = {
    "name": "pingouin",
    "description": "Wrap statistical functions from Pingouin",
    "author": "Maurice Ling",
    "version": "0.2"
}

def t_test(args):
    df = pd.read_csv(args.csv)
    result = ttest(dv=args.dv, between=args.group, data=df)
    print(result)
~~~

---

## 🧪 Tips and Best Practices

- Always define a `PLUGIN_META` dictionary. This is used by plugin discovery tools and documentation generators.
- Validate input arguments before executing functionality.
- Use `argparse` for complex command-line handling.
- Handle exceptions gracefully—plugins shouldn't crash the main application.
- Consider logging instead of printing for advanced use cases.

---

## 🧠 Design Philosophy

As explained in the [SiPy paper](https://github.com/mauriceling/mauriceling.github.io/blob/master/refereed_works2/%5B152%5D%20SiPy.pdf), the plugin architecture emphasizes **modularity**, **ease of extension**, and **personalization**.

This allows researchers, educators, and developers to:
- Create lightweight, task-specific tools.
- Quickly prototype and test new ideas.
- Extend SiPy in a decoupled and maintainable fashion.

---

## 📚 References

- 📄 [SiPy Research Paper (Section: Extension using Plugins)](https://github.com/mauriceling/mauriceling.github.io/blob/master/refereed_works2/%5B152%5D%20SiPy.pdf)
- 📦 [SiPy Plugin Repository](https://github.com/mauriceling/sipy/tree/main/sipy_plugins)
- 🧪 [Pingouin Documentation](https://pingouin-stats.org/)
- 🤣 [JokeAPI](https://jokeapi.dev/)
- 💬 [ZenQuotes API](https://zenquotes.io/)

---

## ✅ Final Checklist

Before you submit or use your plugin:
- [ ] Is it placed in `sipy_plugins/`?
- [ ] Does it have a `PLUGIN_META` block?
- [ ] Are imports clean and minimal?
- [ ] Have you tested it independently?
- [ ] Have you handled errors gracefully?

Happy Hacking 🛠️  
*– SiPy Development Team*