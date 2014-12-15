Multilanguage and how to use:

Language strings are stored in files within the application/lang directory. Within this directory there should be a subdirectory for each language supported by the application.

Example Language File:

<?php

$lang=array();

$lang['test']='Test message';

?>

You can change default language by 

App::setLocale('en');


Retrieving Lines From A Language File. It will return data of 'welcome' key nam inside Message.php file.

echo Lang::get('messages.welcome');


Detect a key name exists or not

if (Lang::has('messages.welcome'))
{
  

}

