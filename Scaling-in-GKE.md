1. Navigate to the GKE cluster that you want to configure autoscaling for.
2. Click on the Workloads tab, then select the deployment that you want to autoscale.
3. In the deployment details view, go to the section at the bottom that says Horizontal Pod Autoscaling and click on Configure:

<img width="1525" alt="Screen Shot 2023-03-27 at 11 35 22 PM" src="https://user-images.githubusercontent.com/25653204/228121240-cbf97277-fad8-4e5c-9370-99a1fd5f6680.png">

Once you click on Configure you will get a pop-up that looks like this:


<img width="551" alt="Screen Shot 2023-03-27 at 11 43 56 PM" src="https://user-images.githubusercontent.com/25653204/228122366-a16a98e1-b9b9-495e-a6da-481d4cd21d21.png">




4. Click the "Enable autoscaling" button.
Configure the autoscaling settings, including the minimum and maximum number of replicas, target CPU utilization, and target memory utilization. You can also configure other advanced options, such as custom metrics.
Click the "Save" button to enable the autoscaling configuration.
