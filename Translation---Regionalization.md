If you are using a regionalized/translated copy of WordPress you can also translate WP Job Manager Paid Listings plugin texts.

First of all your wp-config.php file must reflect the language and region codes you intend to use

Example: Usually in line 72 of wp-config.php
```php
define('WPLANG', 'es_ES');
```

Once the main WordPress language is setup, look for the raw translation files in the WP Job Manager Piad Listings plugin folder:
/wp-content/plugins/wp-job-manager-wc-paid-listings/languages/
Find a file called:
wp-job-manager-wc-paid-listings.pot
Rename this file to:
wp-job-manager-wc-paid-listings-es_ES.pot
Meaning: append the language and region you are using in WordPress after a '-'.

Open the resulting file using POEdit (http://poedit.net/).
Translate the contents and then save.
You'll get two files, one is the original .pot file and another the compact .mo file
Upload these files to the languages folder of your plugin and you're ready to go.