<table>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_info.png" /></th>
<td style="vertical-align:middle;">
<strong>Indeed Integration</strong> is a paid plugin for <strong>WP Job Manager 1.7+</strong> which lets you query and show sponsored results from Indeed when listing jobs, or list only Indeed jobs via a shortcode. <a href="http://mikejolley.com/projects/wp-job-manager/add-ons/indeed-integration/">Read more here.</a>
</td>
</tr>
</table>

## Table of Contents  
- [Installation](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#installation)  
- [Settings](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#settings)
- [Shortcodes](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#shortcodes)
- [Support Policy](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#support-policy)

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Settings
The settings are found in `Job Manager > Settings > Indeed Integration`. The following settings are available:

- **Publisher ID** - To show search results from Indeed you will need a publisher account. Obtain this here: [https://ads.indeed.com/jobroll/signup](https://ads.indeed.com/jobroll/signup)
- **Site type** - Choose where results should come from. Indeed supports Job boards and Employer websites (or both).
- **Attribution** - Indeed require attribution when including their listings. Enable this to automatically display the attribution image.

### The default query settings

- **Default query** - Enter terms to search for by default. By default terms are ANDed. For example, `web designer` would query web design jobs by default.
- **Default location** - Enter a location to search for by default.
- **Default job type** - Choose which type of job to query by default.
- **Default country** - Choose a default country to show jobs from. See [https://ads.indeed.com/jobroll/xmlfeed](https://ads.indeed.com/jobroll/xmlfeed) for the full list of supported country codes.

### Backfill settings

- **Backfilling (no results)** - If there are no jobs found, backfill with X jobs from Indeed instead. Leave blank or set to 0 to disable.
- **Backfill before jobs** - Show a maximum of X jobs from Indeed above your job listings. Leave blank or set to 0 to disable.
- **Backfill after jobs** - Show a maximum of X jobs from Indeed after the last page of your job listings. Leave blank or set to 0 to disable.
- **Backfill per page** - For each page of jobs loaded, show a maximum of X jobs from Indeed. Leave blank or set to 0 to disable.




## Shortcodes

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.