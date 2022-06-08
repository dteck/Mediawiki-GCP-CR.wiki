# Getting Started
The underlying code that runs the wiki relies on a Structured Query Language (SQL) database to store all of the text that is displayed on its pages. This is also where it stores the relationships and links between pages. At its simplest implementation the database lives inside of the container with the wiki code. However since we want this to be able to scale the number of running containers up and down we need to have this database live externally from the Docker container. That way it can be shared by multiple resources at once and will not lose data when scaling.

## Navigate to Cloud SQL
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_01.png">

<br>

On the top left of the screen there are three horizontal white lines. This is generally known as a ["Hamburger"](https://en.wikipedia.org/wiki/Hamburger_button) menu. Clicking on this will fly out a list of [Google Cloud Resources](https://en.wikipedia.org/wiki/Google_Cloud_Platform#Products) that you can set up inside of your project. 
<br>
<br>
To start we will want to set up a SQL server. So we need to scroll down this list until we find the “**Databases**” section and the item “**[SQL](https://console.cloud.google.com/sql)**”.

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

## Creating An Instance
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_02.png">

<br>
To create our database we need to create a new instance. 
<br>
If this is your first instance you will be shown an explainer on what Cloud SQL is and a button to create it. 
<br>
Otherwise there is a plus sign just below the blue bar for creating new instances.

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

## Choosing a Database Engine
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_03.png">

<br>

Google offers more than one type of relational database so we will need to choose which of these we would like to create. For our example we will choose [MySQL](https://www.mysql.com/). 
<br>
<br>
MediaWiki was written with MariaDB in mind but is compatible with MySQL with no other modifications needed. It is possible to configure MediaWiki to use [PostgreSQL](http://www.postgresql.org/) but it requires recompiling the PHP backend and is beyond the scope of this walkthrough. A starting point for this can be found here: [How to compile PHP with PostgreSQL support](https://www.php.net/manual/en/pgsql.installation.php)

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


## Enabling APIs
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_04.png">

Google by default keeps access to Application Programming Interfaces ([APIs](https://en.wikipedia.org/wiki/API)) disabled. This is meant to prevent any accidental use of those services which may cost money. But when you attempt to start up a resource it may ask you to enable APIs associated with it. This will happen many times during our set up if your project has not had them enabled already. It is nothing to worry about it is just Google trying to keep your account as secure as possible.
<br>

## Basic Instance Information
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_05.png">
<br>
We need to give our instance a name. There are some restrictions on this that are listed below the input box. It has to start with a letter and can only be lower case with numbers and hyphens.
<br>
<br>
We also need to set a password. Google includes a feature to generate a secure password for you. I recommend using this feature as it will help keep the database secure while we complete our setup.
<br>
<br>
We will also need to select a database version to use. I selected MySQL version 5.7 as it is explicitly stated as supported in the MediaWiki documentation. However, I believe that newer versions will also work. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Starting Configuration
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_06.png">
<br>
Google offers us a couple of default options to start with when configuration the hardware that our database will run on. Here I select the Development presets but I will be adjusting the hardware and availability to meet my needs. 
<br>
<br>
Keep in mind that the database will always be running. So changes to hardware and availability can result in significant cost increases.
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

## Instance Region and Zone
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_07.png">
<br>

We will need to select the [Region](https://cloud.google.com/compute/docs/regions-zones) and Zone Availability we want for our database. Here we want to keep the region as close to our intended users as possible. For my purposes Iowa makes the most sense. 
<br>
<br>
Keep in mind that you will want to use the same region for all of the resources we set up. Putting resources in different regions will add latency as well as additional data transfer costs. But if your service needs to handle failure it may be a good idea to have it be Multi-zonal. This means there will be more than one copy of it in a region so if a datacenter fails traffic for your service will be directed to another datacenter in the same region.

<br>
<br>
<br>
<br>
<br>
<br>

