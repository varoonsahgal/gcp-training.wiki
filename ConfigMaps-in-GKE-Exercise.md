In the Cloud Shell terminal, download the code for this lab from [GitHub](https://github.com/linuxacademy/content-google-certified-pro-cloud-developer).

cd into the  `content-google-certified-pro-cloud-developer/flask-configmaps/` directory of the cloned Github repository and then we will use Cloud Build to create the container image.

Why are we using Cloud Build ?  Because it looks at the Dockerfile and source code and then creates the Docker image for the application. 

To use Cloud Build, we will run this command: 

```
gcloud builds submit --tag gcr.io/<your-project-id>/flask-configmaps
```

Say yes when it asks if you want to enable and retry - it's asking you because you haven't used gcloud builds in this project before.  It will likely give you an error, so go ahead and retry the command and run it again and it should succeed the second time.

Note that gcr.io is the google container registry.

Note: Replace <your-project-id> with the ID of your project.

The gcloud command basically builds your application using the Dockerfile and creates the Docker image, and then puts the Docker image inside the GCR - the google container registry.

Now, let's create a deployment.yaml file to deploy the app. Note: Replace <your-project-id> with the ID of your project:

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

Create the deployment.

Create a load balancer service to expose the deployment.

After a few minutes, an external IP should be provisioned for the service. View the service and external IP.

Open the external IP in a browser tab to confirm the deployment is working.


## Use a ConfigMap to Add Environment Variables

Create a new ConfigMap called animal-config using the literal values dogs=10 and cats=5.
Update the deployment YAML to create environment variables from this ConfigMap. Add the following under the container image, at the same indentation level. If you are using copy and paste, you may have to correct some indentation. Just make sure that env starts at the same indentation level as the image directive above it.
Re-apply the deployment.
Reload the web page, and the app should now display the environment variables.