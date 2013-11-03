_Application Deadline is a paid plugin for WP Job Manager found here: [http://mikejolley.com/projects/wp-job-manager/add-ons/application-deadline/](http://mikejolley.com/projects/wp-job-manager/add-ons/application-deadline/)_

With this plugin, job listers can set a closing date via a new field on the job submission form. Once this date passes, the job listing is automatically ended (if enabled in the settings).

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Setup

Once installed, there is only 1 setting for your to configure from **Jobs > Settings**, "Automatic deadline expiry". If enabled, once the closing date/deadline passes for a job the job listing will be automatically ended.

![Settings](http://mikejolley.com/wp-content/uploads/2013/11/Screen-Shot-2013-11-03-at-15.34.10.png)

Jobs are checked for expiry **daily at midnight** using WordPress cron.

## Setting a closing date for a job

On the job submission form, you'll notice a new field:

![Closing Date Field](http://mikejolley.com/wp-content/uploads/2013/11/Screen-Shot-2013-11-03-at-15.52.13.png)

This can be filled in manually, or by using the datepicker which is displayed on click.

## Setting and editing dates via admin

When editing a job in the admin area you'll also see a new field labelled "Application closing date". This is a plain text field, so input a date in yyyy-mm-dd format.

## Closing date display on the frontend

Closing dates will be displayed along with the meta on single job listing pages:

![Closing date](http://mikejolley.com/wp-content/uploads/2013/11/Screen-Shot-2013-11-03-at-15.55.09.png)

Within 2 days of the closing date, the text will change colour and show a different icon:

![Expiring](http://mikejolley.com/wp-content/uploads/2013/11/Screen-Shot-2013-11-03-at-15.56.34.png)

Finally, once expired (if jobs are not setup to expire automatically) it will turn red:

![Expired](http://mikejolley.com/wp-content/uploads/2013/11/Screen-Shot-2013-11-03-at-15.58.14.png)

## Sorting jobs by the closing date

When using the `[jobs]` shortcode, to have the jobs sorted by deadline/closing date, use the following:

`[jobs orderby="deadline"]`

## Included styles for the datepicker

To style the jQuery-ui powered datepicker, the following stylesheet is included via Google's API:

`wp_enqueue_style( 'jquery-ui', 'http://ajax.googleapis.com/ajax/libs/jqueryui/1.8.21/themes/smoothness/jquery-ui.css', false, '1.0', false );`

Should you wish to remove these styles and style it manually, you can add the following to your theme's functions.php file:

`wp_dequeue_style( 'jquery-ui' );`

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.