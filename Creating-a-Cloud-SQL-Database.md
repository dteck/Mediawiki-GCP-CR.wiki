# Getting Started
The underlying code that runs the wiki relies on a Structured Query Language (SQL) database to store all of the text that is displayed on its pages. This is also where it stores the relationships and links between pages. At its simplest implementation the database lives inside of the container with the wiki code. However since we want this to be able to scale the number of running containers up and down we need to have this database live externally from the Docker container. That way it can be shared by multiple resources at once and will not lose data when scaling.

## Navigate to Cloud SQL
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_01.png">

<br>

On the top left of the screen there are three horizontal white lines. This is generally known as a ["Hamburger"](https://en.wikipedia.org/wiki/Hamburger_button) menu. 
<br>Clicking on this will fly out a list of [Google Cloud Resources](https://en.wikipedia.org/wiki/Google_Cloud_Platform#Products) that you can set up inside of your project. 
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
<br>
<br>
<br>
<br>
