## Creating a cluster in GCP
In this lab we will create a cluster in GKE - a service provided by GCP.  We will also see how to deploy a microservice to our cluster and how to expose it via a service in kubernetes.

## Projects in GCP
Let's first talk a bit about projects in GCP.

You will notice that when you login to your GCP account there is a default project already created for you.  Keep doing all you work in this class in that project.

<img width="1021" alt="Screen Shot 2023-03-30 at 8 23 19 AM" src="https://user-images.githubusercontent.com/25653204/228834619-0bb14fd5-ae56-475d-99a5-4d5c0842d8f4.png">


What's a project?  There's a few reasons why we would use a project:


1. Organizational structure: Projects provide a way to organize resources within GCP. A project typically represents a single application or a group of related applications. This makes it easier to manage resources and access controls for specific teams or departments within an organization.

2. Billing and cost management: Each GCP project is associated with a billing account, which allows you to manage costs and track spending for each project separately. This can be useful if you have multiple teams or departments using GCP resources, as it provides visibility into how much each team is spending.

3. Resource isolation: Projects provide a way to isolate resources from each other. This is useful if you have multiple applications or teams sharing the same GCP account, as it helps prevent accidental resource deletion or modification.

4. Access control: Projects allow you to set granular access controls for each resource within a project. This means that you can restrict access to specific resources based on user roles or permissions.


Let's go ahead and create a cluster in GKE - search for GKE or Kubernetes Engine in the console search bar. 

Go ahead and enable the Kubernetes engine API:

<img width="1189" alt="Screen Shot 2023-03-30 at 8 15 16 AM" src="https://user-images.githubusercontent.com/25653204/228832718-012fff5b-0dd8-4e15-947b-668464a01542.png">

Then create the Kubernetes cluster:

<img width="784" alt="Screen Shot 2023-03-30 at 8 19 16 AM" src="https://user-images.githubusercontent.com/25653204/228833670-7c89af5b-f03a-4a3a-b119-9bc8ed61487f.png">


We will go with the standard option for now:

<img width="663" alt="Screen Shot 2023-03-25 at 1 51 18 PM" src="https://user-images.githubusercontent.com/25653204/227733468-d0cbc66a-bf95-45a1-b002-bc16f4e10fc5.png">

Leave all the defaults alone with the exception of changeing the name of the cluster to something like `<YourName-cluster>`

> Note that selecting zonal cluster for location type will create a cluster in a single zone, so you will not have any redundancy.  That’s fine for our purposes here.


* Takes about 5 mins to create the clusters!!
* By default it has 3 nodes in the cluster and 2 vCPUs each - so 6 total vCPU’s
* Now we want to deploy microservices to the cluster



￼

## Connect to newly created k8s cluster from cloudshell in GCP


1. Grab the project ID by clicking on the k8s project name up top:


<img width="774" alt="Screen Shot 2023-03-30 at 8 33 19 AM" src="https://user-images.githubusercontent.com/25653204/228837066-78360877-5176-4978-8a11-32defa18f4dd.png">

￼
2. Then, let’s do some work from Google Cloud shell - open it up and click on the terminal:

Go to cloud shell and type “gcloud config set project <your-project-id>” - this will set the context to our GCP project and we will work from there.  Remember to grab and use the project id from step 1

<img width="1330" alt="Screen Shot 2023-03-25 at 2 58 53 PM" src="https://user-images.githubusercontent.com/25653204/227736291-49fec3a7-75c1-4120-9c00-83a7e2df4cdd.png">

Note that when you run this command in cloudshell - it may say that it has to grant access to cloudshell (IAM).

3. Now that we’ve set the project context in cloudshell we want to connect to the k8s cluster so that we can deploy microservices to it!

4. To connect to the cluster, go to the cluster and click on the 3 dots at the end, then click on connect:

<img width="1339" alt="Screen Shot 2023-03-25 at 3 03 34 PM" src="https://user-images.githubusercontent.com/25653204/227736483-16415fbd-0094-4cb8-8a76-9ab4dc284130.png">

Then, grab the command given here to actually connect:

<img width="1019" alt="Screen Shot 2023-03-25 at 3 04 00 PM" src="https://user-images.githubusercontent.com/25653204/227736498-85eaae18-5657-4af3-804c-0c7cfd0f2ccc.png">


The command to connect is then displayed - something like:

`gcloud container clusters get-credentials varoon-cluster --zone us-central1-c --project my-first-k8s-project-380700`

This command will retrieve the cluster credentials and save them locally in the cloud shell so that we can then execute commands against our cluster and create resources inside it going forward.

Then, you can run that command in a cloud shell  - the option should be there to click on so it will run it for you in a cloud shell

5. When the command is run what happens?  Well, it says: “Fetching cluster endpoint and auth data.
kubeconfig entry generated for varoon-cluster.”

What does that mean - what is kubeconfig?

Kubernetes uses a YAML file called kubeconfig to store cluster authentication information for the kubectl CLI. By default, the file is saved at $HOME/.kube in cloud shell


6. Now let's try to deploy an application - basically a micro-service - to K8s. 
And in order to do that we need both a deployment and a service, which we covered before 

This command will create  a deployment based off a pre-existing Docker image that I have created for you:

```
kubectl create deployment hello-world-rest-api --image=in28min/hello-world-rest-api:0.0.1.RELEASE
```


> Why are we using both kubectl and gcloud commands?  Well, for some things you will use the gcloud containers commands. For example, to increase the node pool and for other things you would use the kubectl commands instead (like like to deploy a microservice to the cluster or expose the microservice to the external world).  kubectl is specific to k8s and we can use k8s in aws/azure as well, but gcloud is specific to google cloud and not applicable elsewhere of course


7. To summarize: to create the cluster we use gcloud commands, however to deploy the microservice we use kubectl (cloud neutral) - so basically, different commands for different things!

To expose the microservice - in other words to give us an actual endpoint that can be visited we can run this command (expose deployment) via kubectl - note that this will also create a loadbalancer, which is a type of service.

```
kubectl expose deployment hello-world-rest-api --type=LoadBalancer --port=8080
```

Note that this command creates a K8s service basically (even though it does not look like it).

Note that at first the IP address for the service says <pending> b/c it takes about a minute to create it.

Note that we can also do this `kubectl get services --watch` to keep an eye on the command - watch will keep running the same command intermittently (use CTRL-C to get out of it).

8. You can also send a curl request to the IP address of the service as well
So, something like this - where we grab the external IP address and then append the 8080 to it as well: `curl 34.173.79.153:8080`

Then, you can also access the IP via the browser


> Note that using a manifest is definitely better practice than the command line since it gives us IAC.


This is what the service manifest would look like in yaml format - note the section that says LoadBalancer at the bottom:
```
apiVersion: v1
kind: Service
metadata:
  name: example-service
spec:
  selector:
    app: example
  ports:
    - port: 8765
      targetPort: 9376
  type: LoadBalancer
```
9. So, to summarize - deployments allow us to deploy a microservice (a Docker image, where the mapping is one microservice per Docker image), and services allow us to expose the microservice to the outside world!

