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



