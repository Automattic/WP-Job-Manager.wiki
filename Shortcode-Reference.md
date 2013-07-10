WP Job Manager adds several shortcodes which you can use to display jobs and forms. These are listed below.

## `[jobs]`

This shortcode shows the __job archive__ which is a list of the jobs on your site.

This shortcode takes the following arguments:

* `per_page` - Defaults to the 'per page' option in settings. This controls how many jobs get listed per page.
* `orderby` - Defaults to 'date'. Supports title, ID, name, date, modified, parent, rand.
* `order` - Defaults to 'desc'. Can be set to 'asc' or 'desc' to choose the sorting direction.
* `show_filters` - Defaults to true. Shows filters above the job list letting the user narrow the list by keyword, location, and job type. Once a filter is chosen, active filters are listed above the jobs, as is an 'RSS' link for the current search.
* `show_categories` - Defaults to true when categories are enabled. If enabled, the filters will also show a dropdown letting the user choose a job category to filter by.

### Examples

Show 12 of the most recent jobs without filters and pagination.

```php
[jobs per_page="12" show_filters="false"]
```

## `[submit_job_form]`

## `[job_dashboard]`

## `[job]`

## `[job_summary]`



* [jobs] - Show the job archive
* [submit_job_form] - Frontend submission form
* [job_dashboard] - Output the job dashboard for logged in users
* [job] - Output a single job by ID
* [job_summary] - Output a job summary by ID

