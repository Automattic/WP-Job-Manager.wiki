The __Job submission form__ is shortcode powered and must be added to a WordPress page in order to be used. Create a new page, name it something along the lines of _Submit Job_ and then inside the content area add the shortcode:

```php
[submit_job_form]
```

## Step 1 - Job and Company Detail Fields
The first field in the job form shows the "Your account" row. This field's display varies depending on your settings.

![Your account](http://mikejolley.com/wp-content/uploads/2013/07/Screen-Shot-2013-07-10-at-20.41.34.png)

1. If the user is logged in this shows the currently logged in user.
2. If the user is logged out, accounts are not mandatory, and "Allow account creation" is disabled this shows a sign in link.
3. If the user is logged out, accounts __are__ mandatory, and "Allow account creation" is disabled the form is disabled.
4. If the user is logged out, accounts __are__ mandatory, and "Allow account creation" is __enabled__ an email field is shown to allow signup.

### Job Fields
The top-most part of the form shows the Job Fields - this includes:

* Job Title
* Job Location
* Job Description
* Job Type e.g. freelance
* Job application URL/email address

If categories are enabled in the [settings](https://github.com/mikejolley/WP-Job-Manager/wiki/Settings) that field will also be visible.

![The Job Fields](http://mikejolley.com/wp-content/uploads/2013/07/Screen-Shot-2013-07-10-at-20.36.14-560x515.png)

### Company Fields
Beneath the Job fields there is a section for company information. These include:

* Company name
* Website 
* Tagline - A _short_ description of the company
* Twitter username
* Logo

![The Company Fields](http://mikejolley.com/wp-content/uploads/2013/07/Screen-Shot-2013-07-10-at-20.45.32.png)

### Pre-filled fields
Fields will be pre-filled where appropriate if the user is logged in and has submitted a job in the past.

## Step 2 - Preview
The preview page shows the job details which have been submitted in the style of a single job listing. The user may click "Edit" to change the details of their listing, or "Submit" to submit their listing for viewing or approval (depending on your settings).

## Step 3 - Confirmation
A short message stating the status of their newly created listing.