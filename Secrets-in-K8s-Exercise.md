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

5. Then you can decode the secret values with:

```
echo '[stored value here]' | base64 -d
```


