# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Google Cloud Platform (GCP).

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on Google Cloud Run Instances instead of being run on dedicated virtual machines.

# Setup Process
The steps we need to take to set up the infrastructure and to create our custom images are overly complicated but there is a bit of back and forth that needs to happen to set up our services, set up the page, and then secure everything. The diagram below shows the steps we will be following to complete this setup. 
<br><br>
![](https://github.com/dteck/Mediawiki-GCP-CR/blob/main/github_wiki_images/mediawiki_gcp_setup_process.png?raw=true)
<br>
# Infrastructure Setup
System Diagram: [Google Cloud Run Stateless](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/MediaWiki_GCP_System_Diagram.png)
<br>
[[Create Cloud SQL Database]] <br>
[[Create Storage Buckets]] <br>
[[Create Service Account for FUSE mounting]] <br>
[[Create Artifact Registry]] <br>
[[Create Custom docker Image]] <br>
[[Upload Custom docker Image]] <br>
[[Create Cloud run Instance]] <br>
[[Set Up Wiki]] <br>
[[Secure Cloud SQL]] <br>
[[Upload Wiki Configuration Files]] <br>
[[Update Cloud Run Variables]] <br>
