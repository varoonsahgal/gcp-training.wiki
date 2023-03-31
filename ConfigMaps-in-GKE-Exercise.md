In the Cloud Shell terminal, in your home directory (~) -  do a `git clone` of the code for this lab from [GitHub](https://github.com/varoonsahgal/configmap-exercise-k8s.git).

```
git clone https://github.com/varoonsahgal/configmap-exercise-k8s.git
```

cd into the  `configmap-exercise-k8s/flask-configmaps/` directory of the cloned Github repository and then we will use Cloud Build to create the container image.

Why are we using Cloud Build ?  Because it looks at the Dockerfile and source code and then creates the Docker image for the application. 

To use Cloud Build, we will run this command: 

```
gcloud builds submit --tag gcr.io/<your-project-id>/flask-configmaps
```

Note: Replace `<your-project-id>` with the ID of your project.


Say yes when it asks if you want to enable and retry - it's asking you because you haven't used gcloud builds in this project before.  It will likely give you an error, so go ahead and retry the command and run it again and it should succeed the second time.

Note that gcr.io is the google container registry.

The gcloud command basically builds your application using the Dockerfile and creates the Docker image, and then puts the Docker image inside the GCR - the google container registry.


## Create a deployment.yaml file
Now, let's create a deployment.yaml file to deploy the app. To create this file we can use the editor that comes built in with Cloud shell - just click on `Open editor` which you can see here in the top:

<img width="1518" alt="Screen Shot 2023-03-25 at 11 53 49 PM" src="https://user-images.githubusercontent.com/25653204/227754385-0fbc51a1-d620-4eb8-9e58-49e23784a37a.png">

This gives us a nice IDE that looks like this:

<img width="1514" alt="Screen Shot 2023-03-25 at 11 55 36 PM" src="https://user-images.githubusercontent.com/25653204/227754437-59a6670e-700f-4ae0-ace0-e48d45f9bc3e.png">

Create a new file in the same directory as the README-cloudshell.txt file and name it deployment.yaml:

Note: Where it says image, replace <your-project-id> with the ID of your project again:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-deployment
spec:
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      labels:
        app: flask
    spec:
      containers:
      - name: flask
        image: gcr.io/<your-project-id>/flask-configmaps
        ports:
        - containerPort: 8080
```

Go back to the terminal  - type `cd ~ ` to go back to the home directory.  Then, `ls` to see that the `deployment.yaml` file is present.

Now apply the deployment by doing a `kubectl apply -f deployment.yaml`.

Note that the deployment.yaml is grabbing the image from the GCR container registry - and it is able to do so because we just pushed the image there when we ran the `gcloud builds submit --tag gcr.io/<your-project-id>/flask-configmaps` command.


Next, we want to expose our deployment - remember pods are not exposed by default! How can we expose a deployment through the command line? With `kubectl expose`, which will create a service for us.

Run this command:

```
kubectl expose deployment flask-deployment --port=80 --target-port=8080 --type=LoadBalancer
```
Note that port 808- is the port on which the container runs internally and then 80 is the port on which we are exposing the application to

After a few minutes, an external IP should be provisioned for the service. If you do `kubectl get services` right now you will see this:

<img width="670" alt="Screen Shot 2023-03-26 at 12 36 00 AM" src="https://user-images.githubusercontent.com/25653204/227755528-0d7bc4ab-008b-4feb-ab34-42840cb4f209.png">

Note that External-IP says pending as it's getting that ready.  Wait a few minutes for it to prepare that and re-run the same command: `kubectl get services`.  You should now see an IP address like so:

<img width="786" alt="Screen Shot 2023-03-26 at 12 42 40 AM" src="https://user-images.githubusercontent.com/25653204/227755727-978049f7-b078-4bd3-8f62-0827ebf07575.png">

Grab the IP address and paste it in the browser and you will see a page that looks like this:


<img width="484" alt="Screen Shot 2023-03-26 at 1 13 57 AM" src="https://user-images.githubusercontent.com/25653204/227756721-47d8f4cc-862d-4e81-bb44-a58df492bf8a.png">




View the service and external IP.

Open the external IP in a browser tab to confirm the deployment is working.


## Use a ConfigMap to Add Environment Variables

Create a new ConfigMap called animal-config using the literal values dogs=10 and cats=5.

Let's create a configmap by running this command:

```
kubectl create configmap animal-config --from-literal=dogs=10 --from-literal=cats=5
```

Note that `kubectl get all` will not display the configmap (perhaps a choice made to avoid clutter).  But, `kubectl get cm` or `kubectl get configmap` will display it!


Now we will update the deployment YAML to create environment variables from this ConfigMap:


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-deployment
spec:
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      labels:
        app: flask
    spec:
      containers:
      - name: flask
        image: gcr.io/<your-project-id>/flask-configmaps
        env:
          - name: NUM_DOGS
            valueFrom: 
              configMapKeyRef:
                name: animal-config
                key: dogs
          - name: NUM_CATS
            valueFrom: 
              configMapKeyRef:
                name: animal-config
                key: cats
        ports:
        - containerPort: 8080
```

It should be clear that we are creating 2 env variables here that are each pulling 2 different values from the configmap - referencing the name and the key of the config.

 Add the following under the container image, at the same indentation level. If you are using copy and paste, you may have to correct some indentation. Just make sure that env starts at the same indentation level as the image directive above it.

Re-apply the deployment via `kubectl apply -f deployment.yaml`
Reload the web page, and the app should now display the environment variables.

## final objective
Finally, we want to use a ConfigMap to add a configuration file.

In the cloud editor, create a new file called `animals.cfg` with the following contents:

```
catfood=kibble
dogfood=mixer
fussy_dog=sammy
latest_feed=9pm
```

Create a new ConfigMap called animal-configfile using the file you just created:

```
kubectl create configmap animal-configfile --from-file=animals.cfg
```

Update the deployment YAML to create a volume from this ConfigMap and mount it into the Pod:


```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flask-deployment
spec:
  selector:
    matchLabels:
      app: flask
  template:
    metadata:
      labels:
        app: flask
    spec:
      containers:
      - name: flask
        image: gcr.io/<your-project-id>/flask-configmaps
        env:
          - name: NUM_DOGS
            valueFrom: 
              configMapKeyRef:
                name: animal-config
                key: dogs
          - name: NUM_CATS
            valueFrom: 
              configMapKeyRef:
                name: animal-config
                key: cats
        ports:
        - containerPort: 8080
        volumeMounts: 
          - name: animal-configfile-volume
            mountPath: /data
      volumes:
        - name: animal-configfile-volume
          configMap:
            name: animal-configfile 
```



Why do we create a volume?  To essentially persist some data - so although our pods are mortal, new pods can still use the same volume.




Add the following under the container image, at the same indentation level. If you are using copy and paste, you may have to correct some indentation. Just make sure that volumeMounts starts at the same indentation level as the image directive above it.




Now add the volume to the end of the YAML file. The volumes directive should start at the same indentation level as the containers directive:

Re-apply the deployment.

Reload the web page, and the app should now display the contents of the config file as well.
