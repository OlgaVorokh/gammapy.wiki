This is a short note how to run an **IPython Notebook kernel on a remote server** and connect from a local machine.

1. Start the IPython kernel on the server with the following options:

    `ipython notebook --pylab inline --no-browser --port=7000` 

2. Set up a ssh connection to the server on your local machine with the following options:

    `ssh -N -f -L localhost:7000:localhost:7000 login@server`

3. Now you can access the notebook by directing your browser to:

    `localhost:7000` 
 
4. You can check the host from the notebook by typing:

    ```python
    import socket
    socket.gethostname()
    ```
