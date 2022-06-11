# Getting Started
Now that we have set up our infrastructure it is time to build the [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki) tables and set our configuration options. MediaWiki makes this easy for us by putting itself into setup mode when it cannot find a file called LocalSettings.php. This setup mode will help us build the LocalSettings file that we will then store in our configuration bucket. 

## Navigate to MediaWiki Setup
![](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_00.png)
<br>

From the cloud Run page you will be shown the URL to access your service. Clicking on this will take you to your Mediawiki installation page.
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
<br>
<br>
<br>
<br>
<br>

## Database User Settings
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_05.png">
<br>

The installer will ask you if you would like to use the same account to run your database day to day as you do fore building the tables. This is meant to add a layer of security by allowing you to use one account to build tables and another that cannot build or delete tables to read and write to them in normal operations.
<br>
<br>

In our case once we secure our Cloud SQL server it will not be as important to separate these permissions. So I am opting to use the same account for installation as I am for running the day to day.
<br>
<br>
<br>
<br>

## Name, Namespace, and Administrative Accounts
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_06.png">
<br>

You will now be asked to provide a name for your wiki. This will be how it references itself and for our purposes it will also create the [Namespace](https://en.wikipedia.org/wiki/Namespace) we have it operate in. If you are unfamiliar with namespacing I suggest leaving it as the default option of using the project name as the namespace.
<br>
<br>

You will also be asked to create an administrator account for the wiki. You need to provide a Username and Password that you would like to use. Attaching an email address is optional so I left mine out. 
<br>
<br>

At this point you can tell the installer that you are finished and it will generate your tables and configuration file with default options. I however want to see the rest of the the installer steps and so I select the "**Ask me more Questions**" option before continuing. 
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

## User Rights
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_07.png">
<br>

Here we need to select fi we want the wiki to be public so that anyone who can access it can read and write to it. Or if we want to restrict access in some way like allowing people to read it but not to write to it, or even making it so they cannot read any pages without being logged in.
<br>
<br>

Since in my case I want to make this accessible over the internet but it should be used only by people who work in my organization. I am going to set it to "**private**". This means that people could navigate to the page but will not be able to see any of the contents without first logging in. 
<br>
<br>
<br>
<br>
<br>

## Copyright
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_08.png">
<br>

Since wikis are designed for sharing knowledge you can attach a copyright to each page. Again since I plan on using this for internal work I am going to skip adding a copyright to the pages.
<br>
<br>

To learn more about the differnet copyrights you can go here:
[creativecommons.org](https://creativecommons.org/get-cc-savvy/)
<br>
<br>
<br>

## Email Notifications
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_09.png">
<br>

MediaWiki can be set up to send you notifications for different events. This will require an email server that it can send messages though. I have this option disabled in my setup as I do not want to receive emails about any changes happening on my wiki. 
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

## Page Themes
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_10.png">

Mediawiki ships with three different default themes you can choose from. I personally like the look of MonoBook. So that is what I will use. Each of the options has links to screenshots with it so you can look at the layouts before selecting the one you like best.
<br>
<br>

## Special Pages
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_11.png">
<br>
Mediawiki has several "**Special Pages**"that you can choose to enable. These will show up in the list of pages available to help you perform administrative tasks. 
<br>
<br>
<br>
<br>

For example [Nuke](https://en.wikipedia.org/wiki/Wikipedia:Nuke) is a mass deletion tool for administrators to allow them to roll back all recent changes.
<br>

And [Replace Text](https://www.mediawiki.org/wiki/Extension:Replace_Text) is a tool that allows administrators to search and replace text across ALL pages in a wiki at once.
<br>
<br>
I prefer to enable all of these to give myself the most options for administering the wiki later.

## Page Editors
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_12.png">
<br>

This is where you can set what user interface people see when editing pages. I personally prefer Code Editor which requires that Wikieditor be enabled as well.
<br>
<br>

A word of caution for enabling Visual Editor is that in its current state there may be errors generated when attempting to use it. Some people have found solutions in forums on how to make sure the visual editor operates normally. I will be leaving it disabled.
<br>
<br>

## Parser Hooks
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_13.png">
<br>

Parser Hooks can be thought of as extensions that add abilities to your page. Again I like to add all of them to give myself more options. But One I specifically recommend is the [SyntaxHighlight](https://www.mediawiki.org/wiki/Extension:SyntaxHighlight) which will allow you to add code blocks to your page and define the coding language. It will then highlight the language keywords like an IDE does.
<br>
<br>
<br>
<br>

## Parser Hooks
<img align="left" src="https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/wiki_14.png">
<br>