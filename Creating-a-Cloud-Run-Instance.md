# Getting Started
It is now time to set up our [Cloud Run](https://cloud.google.com/run) Instance that will run our wiki. Cloud run can be thought of as Containers as a Service. In the background it runs a [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) style engine that orchestrates (starts, stops, and scales) containers automatically. The benefit to us is that it is fully managed by Google so we simply provide a container and some operational guidelines and Google handles the rest. On top of this Cloud Run is able to scale the number of running containers down to zero so that if nobody is using our wiki we will not be billed for having an active server running. If someone attempts to view the wiki when it is scaled to zero Google will simply start up a container and show it to our user as if nothing had happened.

## Navigate to Cloud Run
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/cloud_run_01.png">

<br>
