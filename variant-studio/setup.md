## Setup of Orangenomix Variant Studio
Once you have subscribed to the AWS Marketplace listing, just press `Launch`, and you will be presented the following screen, you should go ahead and click `Cloudformation Script` under `Deployment templates`.
![Launching with Cloudformation script.](./imgs/1.launch.png)

Now in the following screen, you need to setup a couple of things,
1. BucketName: the existing S3 bucket with your input data, where results are also written.
2. VpcId: the network where you want the platform to run on.
3. SubnetIds: one or more subnets in that same VPC. They need outbound internet access (or equivalent VPC endpoints), because the machines download the container images and reach S3. Picking several gives AWS more places to find capacity, which helps with Spot.
4. AdminEmail: the first administrator's email. The invitation to sign in to the UI is sent there.

![Feeding parameters to the stack.](./imgs/2.admin-email.png)

Now to access the UI, just go to the main `VariantStudio` stack, and check it's output, there are a number of things shown, go to the `WebUrl` and click it.
![Launching the UI.](./imgs/3.stack-output.png)

A temporal code will arrive to the admin email's inbox you provided before, use that email together with the code to log into the UI, you will be requested to change your password.
![Log into the UI.](./imgs/4.log-into-ui.png)

