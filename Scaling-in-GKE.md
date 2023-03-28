1. Navigate to the GKE cluster that you want to configure autoscaling for.
2. Click on the Workloads tab, then select the deployment that you want to autoscale.
3. In the deployment details view, click on the section at the bottom that says Horizontal Pod Autoscaling:

<img width="1525" alt="Screen Shot 2023-03-27 at 11 35 22 PM" src="https://user-images.githubusercontent.com/25653204/228121240-cbf97277-fad8-4e5c-9370-99a1fd5f6680.png">




Click the "Enable autoscaling" button.
Configure the autoscaling settings, including the minimum and maximum number of replicas, target CPU utilization, and target memory utilization. You can also configure other advanced options, such as custom metrics.
Click the "Save" button to enable the autoscaling configuration.
