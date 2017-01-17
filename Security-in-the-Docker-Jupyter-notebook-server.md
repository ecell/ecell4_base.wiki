You can pull E-Cell4 docker image with `docker pull ecell/ecell4`.
This image includes E-Cell4 and its example Jupyter notebooks.

You need to set up your password or get a token to login there.
E-Cell4 docker image is based on `jupyter/minimal-notebook`. 
See https://github.com/jupyter/docker-stacks/tree/master/minimal-notebook for more details about the `docker run` options.

### Password auth

You need to install IPython and create a hashed password before running the docker image.
(Here we use miniconda IPython as an example.)
```
~/miniconda3/bin/ipython
Python 3.5.2 |Continuum Analytics, Inc.| (default, Jul  2 2016, 17:52:12) 
Type "copyright", "credits" or "license" for more information.

IPython 5.1.0 -- An enhanced Interactive Python.
?         -> Introduction and overview of IPython's features.
%quickref -> Quick reference.
help      -> Python's own help system.
object?   -> Details about 'object', use 'object??' for extra details.

In [1]: from IPython.lib.security import passwd

In [2]: passwd()
Enter password: 
Verify password: 
Out[2]: 'sha1:78345db65767:e156e28013d2f6741a042c44fcc12d21af7b7529'
```

And run the docker image with
```
docker run -d -p 8888:8888 ecell/ecell4 start-notebook.sh --NotebookApp.password='sha1:78345db65767:e156e28013d2f6741a042c44fcc12d21af7b7529'
```

You can see E-Cell4 example Jupyter notebooks after opening `http://localhost:8888` and login.

### Token auth

First run the docker image with
```
docker run -d -p 8888:8888 ecell/ecell4
```
Then get the container name with `docker ps` command
```
docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
f2109e17eb55        ecell/ecell4        "tini -- start-notebo"   40 minutes ago      Up 40 minutes       0.0.0.0:8888->8888/tcp   peaceful_panini
```
And get the token for the container with the follwoing command, in the above case the container ID is `peaceful_panini`.
```
docker exec -it peaceful_panini jupyter notebook list
Currently running servers:
http://localhost:8888/?token=d8872dc7e0d5bd78882dcc326255f9848db24fd1a40711af :: /home/jovyan/work
```
In this case, the token is `d8872dc7e0d5bd78882dcc326255f9848db24fd1a40711af`

By using this token, you can login to the Jupyter Notebook service (`http://localhost:8888`).
