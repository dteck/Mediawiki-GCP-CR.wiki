# Getting Started
Before we move on to editing our LocalSetting.php file we want to go back and secure our Cloud SQL server by removing public access to it. Past this point we will be able to route all of our connections though the Unix Socket that Google creates for us.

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

## Deleting the Authorized Networks
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/sql_secure_01.png">
<br>

Once you open the detail pages for your Cloud SQL instance you will want to go to the **Connections** tab on the left hand menu. this will bring up the page showing connection options and authorized networks. 
<br>
<br>
From here you want to go down the **0.0.0.0/0** network and on the right hand side click the **Trash Can** icon to remove it from the list of authorized networks. After this simply save your changes and now the Cloud SQL server cannot be accessed by any outside connections. 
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

# Next Steps
[[Modifying and Uploading Wiki Configuration Files]]