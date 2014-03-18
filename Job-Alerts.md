_Job Alerts is a paid plugin for WP Job Manager found here: [http://mikejolley.com/projects/wp-job-manager/add-ons/job-alerts/](http://mikejolley.com/projects/wp-job-manager/add-ons/job-alerts/)_

With this plugin, registered users on your site can create job alerts based on searches (by keyword, location keyword, category) which are delivered by email either daily, weekly or fortnightly.

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Setup

To get this plugin working, *first create a page* and call it something along the lines of "My Alerts". Inside the page content add the shortcode:

```
[job_alerts]
```

This will house the page where users setup and manage their alerts after becoming users of your site.

*Note*: This plugin handles the alerts page but not the registration flow. You should use WordPress core functionality for this and set up registration links/explanations for your users so they are aware of the alert functionality.

Once you have your page setup, you can head over to _Job Listings > Settings > Job Alerts_ to configure the plugin's settings.

* __Alert Email Content__ - This option controls the content of your alerts emails. Emails are plain text.
* __Alert Duration__ - Entering a number here will cause a users alerts to expire are X days. When expired, the user can login to their alerts page to re-enable them for another X days.
* __Alerts Page Slug__ - *important*: this is the slug of the page which you setup to house the [job_alerts] shortcode. The plugin uses this for links etc so it knows where to send the users to manage alerts. Use the slug for the page, or if the page is a child of another, add in the format `parent-page-slug/child-page-slug`

## Using job alerts

The job alerts page (which you setup above) will at first show a blank table as no alerts are configured. Click 'add alert' to begin. This will show the add alert form:

![Add Alert](http://mikejolley.com/wp-content/uploads/2013/08/Screen-Shot-2013-08-18-at-20.29.43.png)

When you've setup your alert click 'save'. It will then be activated and displayed in the table:

![Alerts](http://mikejolley.com/wp-content/uploads/2013/08/Screen-Shot-2013-08-18-at-20.31.56.png)

Hovering over an alert will give you the option to:

* Delete the alert
* Disable or enable the alert
* Preview the alert (view matching results) and
* Edit the alert

## How alerts are sent

Once an alert is created (or enabled) a [WordPress cron event will be scheduled](http://codex.wordpress.org/Category:WP-Cron_Functions). When this event is triggered, the alert will be sent and another cron will be scheduled. This process will repeat whilst the alert is active.

## Ensuring cron jobs are triggered for low traffic sites

WP Cron jobs are triggered when the site is visited by a user or bot. If you want cron jobs to trigger more often or more reliably, consider this tutorial: [http://wpdailybits.com/blog/replace-wordpress-cron-with-real-cron-job/74](http://wpdailybits.com/blog/replace-wordpress-cron-with-real-cron-job/74) or try this WordPress plugin http://wordpress.org/plugins/easycron/

## Emails aren't getting sent

Ensure WP cron is not disabled. Check for this in your wp-config file:

```define('DISABLE_WP_CRON', true);```

If you see this, **remove it!**.

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.