<table>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_info.png" /></th>
<td style="vertical-align:middle;">
<strong>Resume Manager</strong> is a paid plugin for <strong>WP Job Manager 1.6+</strong> which lets you have a resume submission form and resume listings. <a href="http://mikejolley.com/projects/wp-job-manager/add-ons/resume-manager/">Read more here.</a>
</td>
</tr>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_download.png" /></th>
<td style="vertical-align:middle;">
<a href="https://gumroad.com/l/wp-job-manager-resumes"><strong>Download/Purchase for $39.</strong>.</a>
</td>
</tr>
</table>

## Table of Contents  
- [Installation](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-installation)  
- [Settings](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-settings)
- [Shortcodes](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-shortcodes)
- [The resume submission process](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-the-resume-submission-process)
- [Applying with a resume](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-applying-with-a-resume)
- [Administrating and creating resumes](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-administrating-and-creating-resumes)
- [Advanced: Overriding Templates](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-advanced-overriding-templates)
- [Advanced: Template tags](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-advanced-template-tags)
- [Advanced: Editing resume submission fields](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-advanced-editing-resume-submission-fields)
- [Support Policy](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#wiki-support-policy)

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Settings
The settings page is found in `Resumes > Settings` and lets you configure the plugin.

![Settings](http://mikejolley.com/wp-content/uploads/2013/12/2013-12-19-at-16.52.png)

### Resume Listings
- **Resumes per page** - How many resumes to show per page by default when using the `[resumes]` shortcode.
- **Resumes categories** - Whether or not resume categories should be enabled.
- **Resumes skills** - Whether or not resume tags should be enabled.

### Resume Submission
- **Account creation** - Whether or not to enable registration on the resume form.
- **Approval required** - Whether or not new resumes need to be approved by an admin before being listed.
- **Submit page slug** - The 'slug' of the resume submission page. Will be used by other plugins when needed.

### Resume Visibility
The options here let you restrict certain views to certain users by setting the minimum capability. [Roles and capabilities are explained here](http://codex.wordpress.org/Roles_and_Capabilities). Enter a capability, and then the plugin will check the user - showing an access denied message if they don't have permission.

## Shortcodes

After installation the first thing you'll need to do is add the shortcodes to your WordPress pages.

### `[submit_resume_form]`
This is the frontend resume submission form which you'll want to add to a page if you intend on having users submitted their resumes to your site.

There are no options needed for this shortcode - just place it in a page (taking extra care to ensure the shortcode is NOT wrapped in any other tags such as 'pre' tags - check by viewing the page in 'text' mode which is part of the WordPress editor).

### `[candidate_dashboard]`
The candidate dashboard is available for logged in users - it displays a users submitted resumes, allowing them to edit or remove them.

There are no options needed for this shortcode either.

### `[resumes]`
This shortcode is used to **output resumes** to a page. It works similarly to the `[jobs]` shortcode. Shortcode arguments include:

- `per_page` - How many resumes to show per page. Defaults to the per page option in resume manager settings.
- `order` - ASC (ascending resume order) or DESC (descending resume order). Defaults to DESC.
- `orderby` - In which order to order resumes. Supports post_title by default, and any others supported by [get_posts](http://codex.wordpress.org/Template_Tags/get_posts#Parameters).
- `show_filters` - Set to true or false, to show the filters above the resume list (to allow searching by location etc).
- `show_categories` - Whether or not to show categories in the filters. This is also controlled in settings (by default).
- `categories` - A comma separated list of category slugs. Only resumes in these categories will be displayed.

**Example**:

```
[resumes categories="cat-1,cat-2" per_page="20"]
```

## The resume submission process
On the frontend resumes can be created **by logged in users** using the resume submission form shortcode (see [Shortcodes](https://github.com/mikejolley/WP-Job-Manager/wiki/resume-manager#shortcodes)).

Upon visiting the form, **step 1** lets the user input resume details including:

1. Their name and contact details
2. Their content/summary for the resume
3. A category and some skills (enabled via settings)
4. Their websites - users can add as many as they want
5. Education and experience - again, users can add as many of these items as they want.

**Step 2** is a preview where they can see how the resume will look. From then they can click back to edit the resume further, or click submit to go to **step 3** where a confirmation is displayed.

## Applying with a resume
You can allow logged in users with resume's on file to apply to jobs using their online resume. To do this:

1. Go to Resumes > Settings and enable the "Allow candidates to apply to jobs with resumes" setting
2. Now when logged in users go to apply for a job (which has its application method set to an email address), they will have the option to submit a form with fields for resume + message.
3. The employer will receive the message and a 'view' link for the resume. This link includes a hash allowing them to bypass any access restrictions on resumes in place so they can view the details online.

![The apply form](http://mikejolley.com/wp-content/uploads/2014/04/2014-04-06-at-11.36.png)

## Administrating and creating resumes
Resumes can be approved, edited, viewed or submitted manually from the **Resumes** top level menu item in WordPress admin. This functionality works a lot like posts and job listings.

## Advanced: Overriding Templates

The following template files are included with this plugin:

Template File Name | Purpose
--- | ---
access-denied-browse-resumes.php | A message which is displayed when the user doesn't have permission to browse resumes on the frontend.
access-denied-contact-details.php | A message which is displayed when the user doesn't have permission to see a users contact details on the frontend.
access-denied-single-resume.php | A message which is displayed when the user doesn't have permission to view a single resume.
account-signin.php | The signin area/field shown on the resume submission form.
candidate-dashboard.php | This is the template used for the candidate dashboard shortcode and lists user resumes, with pagination.
contact-details.php | This template outputs the users contact details (mailto link).
content-resume.php | This is the template used for a resume when displayed in a list (`[resume]` shortcode).
content-single-resume.php | This is the template for the single resume (when viewing it on the frontend).
resume-filters.php | This contains filters for the `[resume]` shortcode, such as keyword and location.
resume-submit.php | This is the form used in the resume submission process.
resume-submitted.php | After a resume is submitted, this message is output.

To override these templates, copy them to `yourtheme/wp-job-manager-resumes/`

## Advanced: Template tags
Throughout the template files, various tags are used to output resume data. These are really mainly just wrappers for [get_post_meta](http://codex.wordpress.org/Function_Reference/get_post_meta) but some handle formatting too. The tags include:

### `the_candidate_location( $map_link = true, $post = null )`
Uses `get_the_candidate_location` and outputs the candidates location including an optional link to google maps.

### `the_candidate_title( $before = '', $after = '', $echo = true, $post = null )`
Uses `get_the_candidate_title` to output the candidates current or desired job title.

### `the_candidate_photo( $size = 'full', $default = null, $post = null )`
Uses `get_the_candidate_photo` to output the candidates photo (or a placeholder).

### `the_resume_category( $post = null )`
Uses `get_the_resume_category` to output the name of the category the resume was posted in.

### `the_resume_status( $post = null )`
Uses `get_the_resume_status` to output the resumes current status e.g. active.

## Advanced: Editing resume submission fields
**Please note I do not support these types of customisations!**

_Editing resume fields works in a similar manner to [editing job submission fields](https://github.com/mikejolley/WP-Job-Manager/wiki/Editing-Job-Submission-Fields) - you use filters._

Editing resume submission fields is possible via the `submit_resume_form_fields` filter. Adding some code to your theme **functions.php** will allow you to edit various fields, or add new ones. See the below example which demonstrates how to change a field's label:

```php
// Add your own function to filter the fields
add_filter( 'submit_resume_form_fields', 'custom_submit_resume_form_fields' );
 
// This is your function which takes the fields, modifies them, and returns them
function custom_submit_resume_form_fields( $fields ) {
 
	// Here we target one of the resume fields (candidate_name) and change it's label
	$fields['resume_fields']['candidate_name']['label'] = "The Candidate Name";
	
	// And return the modified fields
	return $fields;
}
```

View the plugin's source for a full list of fields.

## Editing the meta fields in admin
Fields in admin are of similar structure and can be edited using the 'resume_manager_resume_fields' filter. Each field takes a label, placeholder, type and description arguments.

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.