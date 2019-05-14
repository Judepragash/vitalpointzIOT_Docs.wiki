Thank you for choosing vitalpointz Secure IOT Core/ IOT Core Lite edition. 

This document will walk you through the installation and bring up of the vitalpointz Secure IOT Core /Core Lite in a Digital Ocean droplet.  This guide is not intended to teach concepts or how to use vitalpointz IOT Core/Core Lite software. For that kind of information please refer to our youtube playlist of tutorials. 

In case you face difficulties or require support in installing or restoring from back up vitalpointz IOT Core/Core Lite software, you can find help here:

•	Refer to Vitalpointz IoT Core FAQ pages

•	Contact our technical support via email support@vitalpointz.net

## Installing vitalpointz Secure IOT Core /Core Lite on DigitalOcean

Software release available under DigitalOcean’s marketplace and its minimum resource requirement are provided below 

**Software Edition**         : Vitalpointz Secure IOT Core Lite v1.0.0

**Min.Resource Requirement** : Droplet with 2Core, 4GB RAM and 80GB Disk

Note: Every new instance comes loaded with 1024 device licenses. This means upto 1024 devices can be added and on-boarded on the IOT software without purchasing additional license. 

### Step 1 : Spin up a Droplet

a) Login to your [DigitalOcean](https://cloud.digitalocean.com ) cloud account. 
If you do not have an account with Digitalocean, sign up using this [link](https://m.do.co/c/af19e6df9ca6) to get free credit of $100 for 60 days  

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/DO-marketplace.png)


b) Select vitalpointz IOT Core Lite card and click on ‘Create Droplet’

c) Select the droplet resource sizing. A standard droplet with 2 Core CPU & 4GB RAM is the smallest Iot Core lite needs. 

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/DO-Droplet%20Size.png)

d) Adding Block storage is optional. 

e) Select the datacenter region of your preference.

f) Select additional options as below

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/DO-Addl%20Options.png)

g) Select a SSH Key if you have one already or create your own SSH key and upload it. You can find tutorial on how to create your own SSH Key and upload [here](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/) 

Note: Keep your SSH key safe and handy. It is required to setup the IoT Service (step.2) 

h) Create droplet
Enter One Droplet and provide the host name of your choice. 

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/Do-Finalize.png)

Click Create.

## Step 2: Setup up the IOT Service

a) The droplet is listed once the droplet is ready.

copy the IP address of the droplet.

b) login to droplet from your console using SSH. 

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-SSH2droplet.png)

type 'yes' when prompted by SSH. 

c) The SSH shell presents customized Shell of vitalpointz secure IOT Core/Core Lite.

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-install.png)

type Install to install the IOT Core/Core Lite Software.

d) Accept EULA by typing 'yes' when prompted.

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-EulaAccept.png)

e) Follow the prompt and provide questions. short organization name will be used to construct web address for your instance IOT Core/Core Lite.
![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-Install_root%20creation.png)

f) Enter 'yes' to allow vitalpointz to monitor the performance of the IOT core/Core Lite instance and also to provide periodic software updates and certificate management services.

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-AppMonitoring.png)

g) Review your entries one last time before setting up the service

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO-Install%20final%20Confirm.png)

type 'yes'. 
Now, the IOT core/core lite software will be brought up.

h) When Installation and setting up services are completed, following info will be displayed. 

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO%20Completed.png)

Now, the your instance of IOT Core/IOT Core Lite is available on the given link. 
Check your registered Email for invite mail with first login credential.

i) Enter the URL provided in your browser. Use the registered Email and password sent on email to login.

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO%20WebUI%20UP.png)

j) You will be prompted to change the password. 

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO%20Change%20PWD.png)

k) Now the platform is ready for use.

![](https://github.com/Judepragash/vitalpointzIOT_Docs/raw/master/2%20DO%20Platform%20Ready.png)


## About vitalpointz,Inc

Vitalpointz is a software maker that specializes on developing and offering IOT platform softwares & services. IOT Devices and sensors can be registered on the IOT Platform and on-boarded securely. IOT devices can send or receive data securely, application can be built, Over-the Air software updates can be rolled out to the devices at scale. Vitalpointz IOT Platform also provides various interface methods to transfer the data to external third-party tools and platforms, if so desired. Vitalpointz IOT Platform also bundles various device agents. 

For more information about our product please check our product documentation here. <add link>

If you have any enquires, reach out to us via email : _info@vitalpointz.net_


