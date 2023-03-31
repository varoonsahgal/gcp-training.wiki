Suppose we have this command:

```
kubectl run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"
```

What does it mean exactly?

The command starts a new Kubernetes deployment with the name "load-generator" using the busybox:1.28 Docker image. The deployment runs a single instance of a container that generates load on the web server by repeatedly sending HTTP requests to the "php-apache" endpoint.

Here is a breakdown of each of the command's arguments:

* "run" is a kubectl command used to create and run a new resource.
* "-i" specifies that the command should be run interactively.
* "--tty" allocates a terminal to the container.
* "load-generator" is the name of the deployment to be created.
* "--rm" removes the pod after it finishes execution.
* "--image=busybox:1.28" specifies the Docker image to use for the container.
* "--restart=Never" ensures that the container is not restarted automatically.
* "--" indicates the end of the kubectl command and the beginning of the container command.
* "/bin/sh -c" specifies the shell to be used and the command to be executed.
* "while sleep 0.01; do wget -q -O- http://php-apache/; done" is the command that is executed inside the container. It uses the "wget" command to send an HTTP GET request to the "php-apache" endpoint every 0.01 seconds (i.e., generating load on the server). 
* The "-q" flag is used to suppress output, and "-O-" tells wget to print the downloaded content to the standard output. The command is executed repeatedly as long as the container is running.