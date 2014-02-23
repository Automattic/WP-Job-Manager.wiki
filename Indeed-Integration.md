<table>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_info.png" /></th>
<td style="vertical-align:middle;">
<strong>Indeed Integration</strong> is a paid plugin for <strong>WP Job Manager 1.7+</strong> which lets you query and show sponsored results from Indeed when listing jobs, list Indeed jobs via a shortcode, and list your own listings on Indeed by generating an XML feed. <a href="http://mikejolley.com/projects/wp-job-manager/add-ons/indeed-integration/">Read more here.</a>
</td>
</tr>
</table>

## Table of Contents  
- [Installation](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-installation) 
- [How Indeed Jobs work](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-how-indeed-jobs-work)
- [Settings](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-settings)
- [Shortcodes](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-shortcodes)
- [XML Feed Export](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-xml-feed-export)
- [Support Policy](https://github.com/mikejolley/WP-Job-Manager/wiki/indeed-integration#wiki-support-policy)

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## How Indeed Jobs work

This plugin lets you backfill your job board with results from Indeed dynamically. If a user searches and no results are found in your database for example, you can set this plugin to pull in X results from Indeed's API and display them instead.

Any jobs shown will link right through to Indeed where the user can read more details about a position. 

## Settings

The settings are found in `Job Manager > Settings > Indeed Integration`. The following settings are available:

- **Publisher ID** - To show search results from Indeed you will need a publisher account. Obtain this here: [https://ads.indeed.com/jobroll/signup](https://ads.indeed.com/jobroll/signup). This is also needed in order to generate a feed for exporting to Indeed.
- **Enable Indeed XML feed.** - Choose whether or not you want to generate a job export feed for Indeed. See [http://www.indeed.com/intl/en/xmlinfo.html](http://www.indeed.com/intl/en/xmlinfo.html).
- **Enable backfilling jobs from Indeed** - Choose whether or not you want to display jobs on your site from Indeed.
- **Site type** - Choose where results should come from. Indeed supports Job boards and Employer websites (or both).
- **Attribution** - Indeed require attribution when including their listings. Enable this to automatically display the attribution image.

### The default query settings
When a variable isn't set, for example prior to entering a keyword, these settings control what results are shown.

- **Default query** - Enter terms to search for by default. By default terms are ANDed. For example, `web designer` would query web design jobs by default.
- **Default location** - Enter a location to search for by default.
- **Default job type** - Choose which type of job to query by default.
- **Default country** - Choose a default country to show jobs from. See [https://ads.indeed.com/jobroll/xmlfeed](https://ads.indeed.com/jobroll/xmlfeed) for the full list of supported country codes.

### Backfill settings
This settings control when Indeed jobs get shown and where.

- **Backfilling (no results)** - If there are no jobs found, backfill with X jobs from Indeed instead. Leave blank or set to 0 to disable.
- **Backfill before jobs** - Show a maximum of X jobs from Indeed above your job listings. Leave blank or set to 0 to disable.
- **Backfill after jobs** - Show a maximum of X jobs from Indeed after the last page of your job listings. Leave blank or set to 0 to disable.
- **Backfill per page** - For each page of jobs loaded, show a maximum of X jobs from Indeed. Leave blank or set to 0 to disable.

Once configured, Indeed jobs will be listed where appropriate.

## Shortcodes

The Indeed plugin comes with one shortcode: `[indeed_jobs]`. This lets you list purely jobs from Indeed based on a search you configure. It supports the following arguments:

- `limit` - Defaults to 10 results
- `sort` - Controls the d default sort order (can be set to relevance or date). Defaults to `date`.
- `q` - Controls the default search query. Defaults to what you use in the settings.
- `l` - Controls the default location you search for. Defaults to what you use in the settings.
- `jt` - Controls the job type you are searching for, e.g. fulltime. Defaults to what you use in the settings.
- `start` - Offset (defaults to 0).
- `radius` - Radius (defaults to 25) from your search location.

## XML Feed Export

[Indeed lets you list your own jobs on Indeed if you provide them with an XML Feed](http://www.indeed.com/intl/en/xmlinfo.html). This plugin can generate the feed if you enable it in settings.

All jobs which are published and non-filled will be included in your feed, and when enabled it will be found at `yoursite.com/indeed-job-feed/'. Once your feed is setup and running, [submit it to Indeed here](https://ads.indeed.com/includejobs).

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.