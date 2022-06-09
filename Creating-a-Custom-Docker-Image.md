# Getting Started

With most of our Google infrastructure set up we need to actually create the custom [Docker](https://www.docker.com/) image we will use to run our wiki. this Github repository holds all of the build files you will need to create the image. I have also hosted a precompiled version of the image on DockerHub which you can find here: [dteck04/mediawiki-googlecloud](https://hub.docker.com/r/dteck04/mediawiki-googlecloud)

## Installing Docker
The first step to making a custom Docker image will be to install [Docker](https://www.docker.com/) which can be downloaded from their webpage for free. 
<br>
<br>
Docker also offers its own walkthrough of the installation process here: [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)
<br>
<br>

## Downloading Build Files
In order to make the custom image you will need three files from this repository.
1. The [DockerFile](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/Dockerfile) - This are the instructions docker uses to assemble the custom image
2. The [Image-mods-GCP.sh](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/Image-mods-GCP.sh) shell script - This contains a series of commands that will install our FUSE mounting system, as well as making some modifications to the Apache server to handle files served from network attached storage, and also set up links between our network storage and the wikis default file locations.
1. The [fuse_mount.sh](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/fuse_mount.sh) shell script - This will be run every time the container starts and it will attach our buckets to the container and then start the webserver to show users the wiki pages.

## Building the Customized Image
You want to store all of the files above in one directory together. Then you want to open a command prompt at that location and use docker build command.

```Dockerfile
docker build -t [Region]-docker.pkg.dev/[Project Name]/[Repository Name]/[Image Name]:[Image Tag] .
```
You will need to replace the items in brackets with your projects details
<br>
Example:
* Region = us-central1
* Project Name = wiki
* Repository Name = modified-mediawiki
* Image Name = mediawiki-google
* Image Tag = Ver1

```Dockerfile
docker build -t us-central1-docker.pkg.dev/wiki/modified-mediawiki/mediawiki-google:Ver1 .
```

**Note:** The period after the image tag is important. It tells docker to look in the current directory for the Dockerfile with build instructions.
<br>
<br>
you should now be able to see your newly created image if from your command prompt you use the command

```Dockerfile
docker images
```
It should also automatically appear in your list of images in Docker Desktop if you downlaoded and installed that application.
<br>
<br>

## Pulling the Image from DockerHub
If you do not want to build the image yourself you can pull the already created image from DockerHub by using the following command from your command prompt.

```Dockerfile
docker pull dteck04/mediawiki-googlecloud
```
<br>

# Next Steps
[[Uploading the Custom Docker Image]]