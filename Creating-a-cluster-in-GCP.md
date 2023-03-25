1. To grab the project ID, follow these steps:

Go to the Google Cloud Shell.

Type the following command: `gcloud config set project <your-project-id>`

Note: If you get an access error, you may need to grant access to Cloud Shell in IAM.

2. After setting the project context in Cloud Shell, you need to connect to the Kubernetes cluster to deploy microservices to it. Here's how to do it:

Go to the cluster and click on the three dots at the end.

Click on "Connect".

Copy the command that's displayed, which should look something like this:

`gcloud container clusters get-credentials varoon-cluster --zone us-central1-c --project my-first-k8s-project-380700`

Run this command in Cloud Shell. You can click on the option to run it in Cloud Shell.

3. When you run the command to connect to the cluster, it will fetch the cluster endpoint and authentication data. It will also generate a kubeconfig entry for the cluster. Kubeconfig is a YAML file that stores cluster authentication information for kubectl. By default, the file is saved at $HOME/.kube in Cloud Shell.