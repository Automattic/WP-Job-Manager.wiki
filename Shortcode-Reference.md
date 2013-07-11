WP Job Manager adds several shortcodes which you can use to display jobs and forms. These are listed below.

__An important note for all shortcodes:__ Ensure they are not wrapped with any tags when adding them to your posts/pages. To check this, view the page content in 'html' mode and remove any formatting surrounding the shortcodes. This will prevent styling issues.

## `[jobs]`

This shortcode shows the __job archive__ which is a list of the jobs on your site.

This shortcode takes the following arguments:

* `per_page` - Defaults to the 'per page' option in settings. This controls how many jobs get listed per page.
* `orderby` - Defaults to 'date'. Supports title, ID, name, date, modified, parent, rand.
* `order` - Defaults to 'desc'. Can be set to 'asc' or 'desc' to choose the sorting direction.
* `show_filters` - Defaults to true. Shows filters above the job list letting the user narrow the list by keyword, location, and job type. Once a filter is chosen, active filters are listed above the jobs, as is an 'RSS' link for the current search.
* `show_categories` - Defaults to true when categories are enabled. If enabled, the filters will also show a dropdown letting the user choose a job category to filter by.
* `categories` - Comma separate slugs to limit the jobs to certain categories. This option overrides 'show_categories' if both are set.

### Examples

Show 12 of the most recent jobs without filters and pagination:

```php
[jobs per_page="12" show_filters="false"]
```

Show 20 jobs at a time, ordered by title, with categories disabled:

```php
[jobs per_page="20" orderby="title" show_categories=false]
```

## `[job]`

Outputs a single job by ID. You can find the id by viewing the list of jobs in admin. Example:

```php
[job id="10"]
```

## `[job_summary]`

Outputs a single job's summary by ID. You can find the id by viewing the list of jobs in admin. Example:

```php
[job_summary id="10"]
```

Example output:

![A job summary](http://mikejolley.com/wp-content/uploads/2013/07/Screen-Shot-2013-07-10-at-20.28.44.png)

## `[submit_job_form]`

This shortcode outputs the submit job form. There are no other arguments needed. See [Job Submission Form](https://github.com/mikejolley/WP-Job-Manager/wiki/Job-Submission-Form). Usage:

```php
[submit_job_form]
```

## `[job_dashboard]`

This shortcode outputs the job dashboard used by logged in users. There are no other arguments needed. See [Job Dashboard](https://github.com/mikejolley/WP-Job-Manager/wiki/Job-Dashboard). Usage:

```php
[job_dashboard]
```