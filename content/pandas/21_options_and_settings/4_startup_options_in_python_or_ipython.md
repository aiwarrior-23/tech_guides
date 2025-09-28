# Startup Options in Python/IPython

- Create a `~/.ipython/profile_default/startup/00-pandas.py` file to run on every IPython launch.
- In plain Python scripts, place `pd.set_option(...)` near the top.
- For notebooks, consider an `init.py` cell you reuse across projects.
