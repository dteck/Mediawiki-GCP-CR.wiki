# Getting Started

While the pages of our wiki will be stored in the MySQL database any uploaded files or images will need to be stored somewhere outside of our database and outside of our container. Google offers a relatively cheap storage solution with its [Buckets](https://cloud.google.com/storage/docs/introduction) that we can leverage as a file store. 
<br>
<br>
It should be noted that using google buckets to store files for our server less Cloud Run instance does introduce some latency that may be a problem if you need something with fast read and write times. In my use case I am more concerned with keeping costs down and I do not expect a large amount of traffic to these files.
<br>
<br>

## Navigate to Cloud Storage
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/storage_01.png">
<br>

On the top left of the screen there are three horizontal white lines. This is generally known as a ["Hamburger"](https://en.wikipedia.org/wiki/Hamburger_button) menu. Clicking on this will fly out a list of [Google Cloud Resources](https://en.wikipedia.org/wiki/Google_Cloud_Platform#Products) that you can set up inside of your project. 
<br>
<br>
To start we will want to go to Cloud Storage. So we need to scroll down this list until we find the “**Storage**” section and the item “**[Cloud Storage](https://cloud.google.com/storage/docs/introduction)**”.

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

## Storage Overview - Create Buckets
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/storage_02.png">
<br>

The Cloud Storage menu item will take you to the cloud storage overview page. Here any buckets you have already created will be listed. Since this is our first time creating a bucket there is an information screen describing buckets and showing you a button to **Create Bucket**. We will click on that button and walk though the setup in the next steps.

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

## Bucket Name
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/storage_03.png">
<br>

Here we need to provide a name for our bucket. It is important to note that the name needs to be unique across all of Google Cloud. If a name has already been taken Google will display a warning message and ask you to pick another name.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Bucket Region
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/storage_04.png">
<br>

Here we need to select what region or regions we want our buckets to be stored in. We are given the option to have our data stored in multiple regions which helps prevent data loss due to disaster as well as letting google route users to the fastest location if our users are in different regions. You can also set the buckets to se a region pair which is determined by Google to keep your data safe while minimizing latency. The last option is to have the data stored in a single [Region](https://cloud.google.com/storage/docs/locations#location-r). This is the lowest cost option and again I am less concerned with the risk of data loss from disaster so this is an acceptable choice for me. Always review your personal use case when making these decisions.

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

## Storage Class
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/storage_05.png">
<br>

Next we need to select a [Storage Class](https://cloud.google.com/storage/docs/storage-classes#classes). The easiest way to understand the different classes is to think about how often you expect to access the data. Standard is best for daily data use, Nearline is for data accessed once a month, coldline is data accessed every 3 or 4 months, and archive is data accessed less than once a year. 
<br>
<br>
As you access the data less and less the cost to store the data goes down, but at the same time the cost to read the data goes up. 
<br>
<br>
For the purposed of the wiki I am going to use the **Standard** storage class. The price is slightly higher to store the data but not knowing how often the data will be read by users means I also need to minimize my read costs. 