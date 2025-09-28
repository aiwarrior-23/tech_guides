# Creating Virtual Environments: Setting Up a Nets Session

Python’s built-in `venv` module creates isolated environments—your personal training nets for each project.

## Creating an environment
```bash
python -m venv venv
```
This command builds a `venv` directory containing a private interpreter and site-packages folder.

## Activating
```bash
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate    # Windows
```
Activation switches your prompt, signalling that you are inside the project’s nets.

## Deactivating
```bash
deactivate
```
Exit the environment when you wrap up, keeping global Python untouched.

With dedicated environments, experiments stay organised and reproducible across the squad.
