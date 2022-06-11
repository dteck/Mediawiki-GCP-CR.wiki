# Getting Started
Now that we have set up our infrastructure it is time to build the [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki) tables and set our configuration options. MediaWiki makes this easy for us by putting itself into setup mode when it cannot find a file called LocalSettings.php. This setup mode will help us build the LocalSettings file that we will then store in our configuration bucket. 

## Navigate to MediaWiki Setup
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_00.png">
<br>

From the cloud Run page you will be shown the URL to access your service. Clicking on this will take you to your Mediawiki installation page.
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

## Setup Landing Page
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_01.png">
<br>

Since the MediaWiki installation cannot find a copy of LocalSettings.php it will display this error page. Which at the bottom contains a link to "set up the wiki". We will want to follow this link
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

## Language Settings
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_02.png">
<br>

The first step is to tell the installer what language you speak and what language you want your wiki to be displayed in.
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

## Environment checks
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_03.png">
<br>

Here the installer will check to make sure the system it is running on is capable of serving the wiki pages. Since our service runs from a container published by MediaWiki itself we know that these checks will pass. 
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

## Connecting to your Database
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_04.png">
<br>

On this page you will be asked to enter what type of database you are using. We created a MySql database so we will select that option. 
<br>
<br>
Next you will need to enter the the Database host which is the IP Address of your database. This can be found on the overview page of your Cloud SQL page.
<br>
<br>
You will need to set a name for the database that will be created in your Cloud SQL server. I have used the default value of "my_wiki".
<br>
<br>
You can also set a prefix for your tables if you want to be able to run more than one wiki on the same Cloud SQL server.
<br>
<br>
Finally you will be asked to provide the Username and Password for your database.
<br>
<br>
When you click continue the page will attempt to connect to your database just to make sure the credential you provided work. If they fail it will ask you to reenter them before moving on.



