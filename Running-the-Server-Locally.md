# Running the Server
From the root directory run
``` sh
$ python manage.py runserver
```
and browse to `http://localhost:8000`.

# Dependencies
- python3
- django (latest stable version)

TODO not actually listing deps here; unmanageable

## Note on Installing Python Packages
You may be interested in setting up a virtual environment, especially since you probably already have python & its various libs on your system already.
> A Virtual Environment is a tool to keep the dependencies required by different projects 
> in separate places, by creating virtual Python environments for them. It solves
> the “Project X depends on version 1.x but, Project Y needs 4.x” dilemma, and keeps
> your global site-packages directory clean and manageable.
>
> For example, you can work on a project which requires Django 1.3 while also 
> maintaining a project which requires Django 1.0.

(from http://docs.python-guide.org/en/latest/dev/virtualenvs/)

Your workflow will look like
```
$ python -m venv <your-virtual-env> # this is a one-time step
$ source your-virtual-env/bin/activate
(your-virtual-env) $ python manage.py runserver # or whatever you want to do
(your-virtual-env) $ deactivate
$ # that thing in parenthesis is gone. we've left the virtual environment, yay
```
