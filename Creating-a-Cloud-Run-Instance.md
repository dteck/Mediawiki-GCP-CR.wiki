# Getting Started
It is now time to set up our [Cloud Run](https://cloud.google.com/run) Instance that will run our wiki. Cloud run can be thought of as Containers as a Service. In the background it runs a [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) style engine that orchestrates (starts, stops, and scales) containers automatically. The benefit to us is that it is fully managed by Google so we simply provide a container and some operational guidelines and Google handles the rest. On top of this Cloud Run is able to scale the number of running containers down to zero so that if nobody is using our wiki we will not be billed for having an active server running. If someone attempts to view the wiki when it is scaled to zero Google will simply start up a container and show it to our user as if nothing had happened.

## Navigate to Cloud Run
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_01.png">
<br>

On the top left of the screen there are three horizontal white lines. This is generally known as a ["Hamburger"](https://en.wikipedia.org/wiki/Hamburger_button) menu. Clicking on this will fly out a list of [Google Cloud Resources](https://en.wikipedia.org/wiki/Google_Cloud_Platform#Products) that you can set up inside of your project. 
<br>
<br>
To set up our Cloud Run instance we need to scroll down this list until we find the “**Serverless**” section and the item “**[Cloud Run](https://cloud.google.com/run)**”.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Create Service
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_02.png">
<br>

Google refers to Cloud Run instances as Services so for your first instance you will be shown a button to "**Create Service**". As well as being shown a brief description of what Cloud Run services are
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Select Image
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_03.png">
<br>
<img align="right" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_03_1.png">
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

You will be asked to select a container image to use when starting the service. clicking on the Select button will being up a second menu where you will want to select your **Artifact Registry** then use the arrow buttons to navigate to your **Repository** and your desired **Image** and **Version**.
<br>
<br>
<br>
<br>
<br>

## CPU Allocation
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_04.png">
<br>

You will be given the options to have the CPU only on when it is handling a request or to have one fully dedicated to your service. In my case I am happy to let the CPU idle when my service is not being used. This means I will not be billed when my service is not in use.
<br>
<br>
<br>

## Autoscaling
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_05.png">
<br>

Another trick that Cloud Run can do is to launch multiple containers with the same image and route traffic to each one separately to handle large volumes of requests. Then as the demand decreased it can shut down unused containers to save costs. 
<br>
<br>
In my case I am allowing it to scale all the way down to zero containers. This is effectively having no service running. It means that there will be a small delay of a few seconds for the first person to come along and request my service ([Cold Starts](https://cloud.google.com/run/docs/configuring/min-instances)). But it also means that when not in use I will not be billed for having resources allocated.

## Allowed Traffic
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_06.png">
<br>

Google will allow you to select where you want to allow traffic from. This is generally used when you have a service you want to use but you want to make sure it is not available to the public. You can use this to allow only internal traffic from your account or set up your own internal load balancer. 
<br>
<br>

For our purposes we will "**allow all traffic**" as this will let people reach our service from the internet.
<br>
<br>

## Authentication
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_07.png">
<br>

Just because we are allowing people to navigate to our page does not mean that we are allowing them access to it. With this option we can either allow everyone to access our service or we can restrict it to only people who have authenticated with our [IAM](https://cloud.google.com/iam) policy.
<br>
<br>

## Container Options
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_08.png">
<br>

Here we need to tell Google what port inside of the container to send traffic to. For our purposes we want to use port 80. that is where the Apache web server is listening.
<br>
<br>
There is also a section for changing the Entry point and Arguments that are run when the container starts. I recommend leaving these blank if you do not know what you are doing. These are set in the Dockerfile when creating the image and making changes can cause the container to crash. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Capacity
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_09.png">
<br>

Here we can set how much RAM and how many CPUs to attach to each container. As well as how long to wait for a response from a container, and how many connections we believe that each container can handle at once.
<br>
<br>

To properly determine these numbers we would need to perform some load testing but for now I am going with 1 CPU and 0.5GB of Ram with a wait of 300 seconds and a maximum of 80 connections per container. 
<br>
<br>
<br>
<br>

## Execution Environment
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_second_gen.png">
<br>
<br>
Here we need to select the execution environment that our container will run on. We will need to run our containers on "Second Generation" as this environment allows us to access the filesystem. This filesystem access is how we mount our buckets as volumes.
<br>
<br>
<br>
<br>
<br>
<br>

## Environmental Variables and Secrets
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_10.png">
<br>

This is where we will add any details that we want to expose to the system as [Environment variables](https://en.wikipedia.org/wiki/Environment_variable). For our purposes we will use these variables as a way to remove sensitive information from the container as well as to provide an easily updateable external source of information.

* **FQDN**: Stands for Fully Qualified Domain Name. This will be updated in a later step after we launch our service and are given its Uniform Resource Locator (URL)
* **DBHOST**: This is where we will set the location of a Unix Socket that connects our container to our database. Using both the MediaWiki and the Google Cloud requirements it will need to be in the form of "localhost:/cloudsql/[Cloud SQL Connection Name]"
* **DBNAME**: This will be the name of our database inside of Cloud SQL
* **DBPREFIX**: This will be a prefix to our table names (if applicable)
* **DBUSER**: Username used to access your Cloud SQL databse
* **DBPASS**: Password used to access your Cloud SQL databse
* **CONFIGBUCKET**: Name of the storage bucket to hold configuration files
* **IMAGEBUCKET**: Name of the storage bucket to hold uploaded images and files
<br>
<br>

Do not worry about knowing what values to add here yet. We are simply adding them now so that we can update the values in a later step. 
<br>
<br>

Secrets are another way to attach sensitive information to a container that we will not be using or covering in this instance.
<br>
<br>

## Cloud SQL Connection
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_11.png">
<br>

In the connections tab we find an option to add a connection to Cloud SQL. This builds the Unix Socket between the Cloud Run instance and our Cloud SQL instance. We will want to Add the connection to our Cloud SQL server.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_12.png">
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>


## Service Account
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_13.png">
<br>

Under the Security Tab we are able to select which service account we would like to attach to our Cloud Run Instance. We will want to select the FUSE service account we created in previous steps ([[Creating a Service Account]]).
<br>
<br>

without selecting our created service account then container will not be able to connect to our storage buckets. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Instance Overview
![](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_15.png)
<br>

with all of our options set we can create our new Cloud Run Instance. It may take serval minutes for Google to build up your service, but once it has started you will be shown a screen like the one above that tells you the URL to the container and several key metrics for its performance.
<br>
<br>

# Next Steps
[[Setting Up your Wiki]]