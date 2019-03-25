If you're not familiar with the Jupyter Notebook, this page will serve as a quick reference to get started with the code samples in [/notebooks](https://github.com/unofficialaciguide/aci-python/tree/master/notebooks). The full docs are available at [jupyter-notebook.readthedocs.io](https://jupyter-notebook.readthedocs.io/en/stable/).

Jupyter notebook uses the [iPython kernel](https://ipython.readthedocs.io/en/stable/) to provide an interactive Python session in a web browser interface. This gives you an development environment to execute "cells" of code that can be executed independently for feedback, yet variables and output persists across cell execution. Additionally, objects can be called directly to display their contents, while visualization libraries like Matplotlib can display/update graphs inline.

To start the Jupyter notebook, open a new terminal window, activate your Python environment, and then type "jupyter notebook".

[[img/00_starting.png]]

You'll notice that the startup output includes a URL with security token. This allows you to re-access the notebook if you close out your browser by accident or on purpose (the notebook server will continue to run until you hit Ctrl-C in the terminal window).

Jupyter will also open your default browser and show directory contents from where you launched it:

[[img/00_window.png]]

When you double-click a file with the .ipynb extension, you see a window like this:

[[img/01_overview.png]]