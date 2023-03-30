1. First go ahead and open up a cloud shell in GCP from where we will run our kubectl commands. Let's store the secret data in a file. In this example, we will place a username and password in two files.

```
echo -n 'admin' > ./username.txt
echo -n 'Autozonepwd@1' > ./password.txt
```
Then, kubectl can package these files into a 'Secret' object on the API server.

2. Create the secret using this command:
```
kubectl create secret generic ks-user-pass --from-file=./username.txt --from-file=./password.txt
```

When you use the --from-literal or --from-file options to create a secret (as we clearly did above), kubectl encodes the secret data with base64 by default.

A Generic Secret is a key-value pair where the key is the name of the data and the value is the sensitive information you want to store. 


3. You can look up secrets with get and describe as follows:

```
kubectl get secrets
kubectl describe secrets/ks-user-pass
```

4. Secrets are masked by default. If you need to obtain the value of a stored secret, you may use the following commands:

```
kubectl get secret ks-user-pass -o yaml
```

When you use the kubectl get command with the -o yaml option, it will output the resource(s) in YAML format. For example, if you run the command kubectl get pods my-pod -o yaml, it will output the YAML representation of the my-pod Pod resource.

The output of the command should look something like this:

```
apiVersion: v1
data:
  password.txt: QXV0b3pvbmVwd2RAMQ==
  username.txt: YWRtaW4=
kind: Secret
metadata:
  creationTimestamp: "2023-03-29T21:35:13Z"
  name: ks-user-pass
  namespace: default
  resourceVersion: "2958114"
  uid: ae5db7e7-5df6-4436-a61f-7283647eeafb
type: Opaque
```

5. Then you can decode the secret values with:

```
echo '[stored value here]' | base64 -d
```

You can clearly see how to decode something that's base64 encoded to retrieve the actual secret value!

However, it is important to note that base64 encoding is not encryption - encoding is really just obfuscation, and the encoded data can be easily decoded by anyone who has access to the secret. So, you should avoid storing sensitive data in plain text in Kubernetes secrets, and use encryption tools like Hashicorp Vault or sealed secrets to protect sensitive data.

So, in a real enterprise - this is not the method you would use for storing secrets.  You would typically use yamls.

## Creating secrets through a YAML file

1. Inside cloud editor, which you can find by going to "Open Editor":
<img width="1164" alt="Screen Shot 2023-03-29 at 6 18 07 PM" src="https://user-images.githubusercontent.com/25653204/228680438-f05e9d0f-a7f8-4196-8b47-ce635e0eac6d.png">

Create a new file called `ks-secret-config.yaml` with these contents:

```
apiVersion: v1
kind: Secret
metadata:
  name: ks-secret-config
type: Opaque
stringData:
  config.yaml: |-
    apiUrl: https://ks.api.com/api/v1
    username: admin
    password: Autozonepwd@1
```
Also - what is the stringData field exactly? the stringData field is an alternative to the data field for creating a secret in a YAML file.

The stringData field allows you to specify the key-value pairs of the secret using plain text strings instead of base64-encoded strings, as is the case with the data field. This means you can create secrets without having to manually encode the values in base64.


In Kubernetes, the | symbol is used in YAML files to indicate a block scalar style for a string value.

A block scalar style allows you to define a multi-line string without having to escape any special characters or using quotes. It is especially useful for storing long strings, such as certificates or private keys, as Kubernetes secrets.

2. Then create the secret with:

```
kubectl create -f ks-secret-config.yaml
```

3. You may look at the fields by getting the secret in YAML, and then passing the config.yaml field through the decoder.

```
kubectl get secret ks-secret-config -o yaml
echo '[stored value here]' | base64 -d
```

## Utilizing secrets

Thus far, we have seen how to create secrets both from the command line and from a YAML file - but the most important thing is that an application needs to consume and use that secret - ie how do we pass a database username and password stored as a secret to our pod (which encapsulates our application)?

Let's see how to do that:


1.  Secrets may be passed to pods through mounted volumes or through environment variables.

The following is an example as to how volumeMounts specified in a pod's YAML file may be used:

Create a file with the contents of this file and name it ks-pod.yaml:
```
apiVersion: v1
kind: Pod
metadata:
  name: ks-pod
  namespace: default
spec:
  containers:
  - name: ks-pod
    image: busybox
    command:
      - sleep
      - "10000"
    volumeMounts:
    - name: ks-path
      mountPath: "/etc/ks-path"
      readOnly: true
  restartPolicy: Never
  volumes:
  - name: ks-path
    secret:
      secretName: ks-secret-config
      items:
      - key: config.yaml
        path: config.yaml
        mode: 400
```

What is this yaml doing exactly?

The containers field specifies a single container named ks-pod that uses the Busybox image. The container will run a single command (sleep 10000) and will mount a volume named ks-path.

The volumeMounts field specifies the details of how the volume should be mounted inside the container. In this case, the ks-path volume will be mounted at the path /etc/ks-path, and it will be read-only (readOnly: true).

The volumes field specifies the details of the volume itself. In this case, the volume is defined as a Kubernetes secret (secret), with the name ks-secret-config. The items field specifies which specific key-value pairs from the secret should be mounted as files inside the container. 

In this case, only a single file is being mounted (config.yaml) and it will be mounted at the same path inside the container (path: config.yaml). Additionally, the mode field specifies the file permissions for the mounted file (400, meaning read-only for the file owner).

Overall, this YAML file defines a Kubernetes Pod that runs a Busybox container and mounts a Kubernetes secret as a read-only volume to provide additional configuration information.



2. Then, create the pod:

```
kubectl create -f ks-pod.yaml
```

After creating the pod, verify it is ready.

```
kubectl get pods
```
Once the pod is ready, exec a shell in the pod container.

```
kubectl exec -it ks-pod -- sh
```
Once you are inside the busybox container, lets have a look at our secrets.

```
cd /etc/ks-path
ls -l
cat config.yaml
```

## Pass Secrets to a pod through an environment variable.

1. Now lets do an example where we can get these secrets through an environment variable.  Create a file named `ks-pod-env.yaml` with these contents:

```
apiVersion: v1
kind: Pod
metadata:
  name: ks-pod-env
spec:
  containers:
  - name: ks-pod-env
    image: busybox
    command:
      - sleep
      - "10000"
    env:
      - name: SECRET_CONFIG
        valueFrom:
          secretKeyRef:
            name: ks-secret-config
            key: config.yaml
  restartPolicy: Never
```

Now go ahead and create the pod:

```
kubectl create -f ks-pod-env.yaml
```

Lets go have a look.

```
kubectl exec -it ks-pod-env -- sh
```

And finally, let's check our variable:

```
echo $SECRET_CONFIG
```
 
