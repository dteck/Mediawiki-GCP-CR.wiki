# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Google Cloud Platform (GCP).

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on Google Cloud Run Instances instead of being run on dedicated virtual machines.

# Setup Process
The steps we need to take to set up the infrastructure and to create our custom images are not overly complicated but there is a bit of back and forth that needs to happen to set up our services, set up the page, and then secure everything. The diagram below shows the steps we will be following to complete this setup. 
<br><br>
![](https://github.com/dteck/Mediawiki-GCP-CR/blob/main/github_wiki_images/mediawiki_gcp_setup_process.png?raw=true)
<br>
# Infrastructure Setup
System Diagram: [Google Cloud Run Stateless](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/MediaWiki_GCP_System_Diagram.png)
<br>
* [[Creating a Cloud SQL Database]] <br>
* [[Creating Storage Buckets]] <br>
* [[Creating a Service Account]] <br>
* [[Creating an Artifact Registry]] <br>
* [[Creating a Custom Docker Image]] <br>
* [[Uploading the Custom Docker Image]] <br>
* [[Creating a Cloud Run Instance]] <br>
* [[Setting Up your Wiki]] <br>
* [[Securing Cloud SQL]] <br>
* [[Modifying and Uploading Wiki Configuration Files]] <br>
* [[Updating Cloud Run Variables]] <br>
