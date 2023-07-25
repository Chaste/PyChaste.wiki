To use the PyChaste Docker image:

* Install Docker: detailed guidance on how to do this can be found on [docker.com](https://www.docker.com).

* Launch a container with the `chaste/pychaste` docker image:
```
docker run -it --rm -p 8888:8888 chaste/pychaste
```

* Open a web browser to http://localhost::8888 to interact with the Jupyter Notebook in the container.