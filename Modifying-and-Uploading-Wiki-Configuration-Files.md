# Getting Started
The reason we want to make some manual edits to our LocalSettings.php file is so that we can tell our Wiki to read certain values from our environmental variables instead of having them hard coded into this file. This will make it much easier to make updates or migrate later if needed. It also makes sure that if this file were to be compromised that nothing sensitive exists inside of it. 
<br>
<br>

## Editing LocalSettings.php
This file can be opened with the text editor of your choice. I personally prefer [Notepad++](https://notepad-plus-plus.org/downloads/) as it allows me to do syntax highlighting, but the built in windows notepad will work just as well.
<br>
<br>

We are looking for some very specific settings we want to update. This list below shows the settings as well as the syntax and values we want to set them to. PHP is able to read environmental variables with the **getenv('[ENV Name]');** syntax. 

```php
$wgServer = getenv('FQDN');
$wgLogos = [ '1x' => "$wgResourceBasePath/wiki.png" ];
$wgDBserver = getenv('DBHOST');
$wgDBname = getenv('DBNAME');
$wgDBuser = getenv('DBUSER');
$wgDBpassword = getenv('DBPASS');
$wgRateLimits = [
        // Page edits
        'edit' => [
                'ip' => [ 9000, 60 ],
                'newbie' => [ 9000, 60 ],
                'user' => [ 9000, 60 ],
        ]];
$wgDBprefix = getenv('DBPREFIX');
```
<br>

The $wgRateLimits code will likely not be included in the default LocalSettings.php file that was created. This code block changes the number of pages that can be edited per minute by a user. In my use case I plan on running scripts to automate administrative tasks and will want those scripts to be able to make hundreds of updates without having to wait on a cooldown timer.
<br>
<br>

I recommend searching the file for the setting name and then copy and pasting the values from above in place of whatever is there currently.
<br>
<br>

## Uploading LocalSettings.php to your Configuration Bucket
Navigate back to your Cloud Storage and find your configuration bucket.
<br>
![](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/Config_files_01.png)
<br>
<br>
From here you will want to use the **Upload Files** function
<br>
![](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/Config_files_02.png)
<br>
<br>
Upload your modified copy of the **LocalSetting.php** Note that the name must be the same.
<br>
You can also upload any image you want to use as your logo. 
<br>
This must be **135x135** pixels and named **wiki.png**.
<br>
![](https://raw.githubusercontent.com/dteck/Mediawiki-GCP-CR/main/github_wiki_images/Config_files_03.png)
<br>
<br>

# Next Steps
[[Updating Cloud Run Variables]]