_Job Tags is a paid plugin for WP Job Manager found here: [http://mikejolley.com/projects/wp-job-manager/add-ons/job-tags/](http://mikejolley.com/projects/wp-job-manager/add-ons/job-tags/)_

Using this plugin you can add a new 'job tags' field to the submit process, show jobs filtered by tag via shortcodes, and add tag filtering to the standard jobs shortcode.

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Setup

After installation, head over to _Job Listings > Settings_ to configure the plugin.

* __Job Listings > Enable Tag Archives__ - Enabling tag archives will make job tags (inside jobs and tag clouds) link through to an archive of all jobs with said tag. Please note, tag archives will look like your post archives unless you create a special template to handle the display of job listings called taxonomy-job_listing_tag.php inside your theme. Creating this template is beyond the scope of this plugin and support.
* __Job Submission > Maximum Job Tags__ - Entering a number here will limit the amount of jobs a user can define when submitting a job.

## Modifications to the Job Submission Flow

This plugin will add a 'Job Tags' field to the Job Submission Process. Here a user can comma separate tags for things such as skills and technologies.

Tags equal to or smaller than 3 characters will be assumed to be abbreviations and will be forced uppercase. Any other tags will be lowercase. This is to prevent duplicate tags.

## Tag Display

Jobs tags will be listed after the job description. They will only be linked if you enable the 'Enable Tag Archives' option.

## Tag Filters

The standard [jobs] shortcode will be automatically enhanced with a 'filter by tag' section __when at least 1 tag is assigned to a job listing__. This will show a tag cloud which when clicked filters the list of jobs.

This can be disabled by adding 'show_tags=false' to the shortcode. e.g.

```[jobs show_tags=false]```

## The Tag Cloud Shortcode

This plugin adds a `[job_tag_cloud]` shortcode which will show job tags in a shortcode. This shortcode accepts all arguments supported by [the wp_tag_cloud() function](http://codex.wordpress.org/Function_Reference/wp_tag_cloud).

Tags will only be linked if the 'Enable Tag Archives' option is enabled in the settings.
__Example_: Show 10 tags ordered by count:

```[job_tag_cloud orderby="count" number="10"]```

===-

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.