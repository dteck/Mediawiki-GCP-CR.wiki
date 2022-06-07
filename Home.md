# Background
These pages will walk though how to set up a Wikipedia style (Media Wiki) page on Google Cloud Platform (GCP).

Media wiki the organization that maintains the underlying code for Wikipedia offers the source code to anyone who wants to use it. They also package their code into docker images so people can spin up containers with minimal set up. This project takes those images and modifies them so that they can be run stateless on Google Cloud Run Instances instead of being run on dedicated virtual machines.