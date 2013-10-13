Editing job submission fields is possible via the `submit_job_form_fields` filter. Adding some code to your theme **functions.php** will allow you to edit various fields, or add new ones. See the below example which demonstrates how to change a field's label:

```php
// Add your own function to filter the fields
add_filter( 'submit_job_form_fields', 'custom_submit_job_form_fields' );
 
// This is your function which takes the fields, modifies them, and returns them
// You can see the fields which can be changed here: https://github.com/mikejolley/WP-Job-Manager/blob/v1.2.0/includes/forms/class-wp-job-manager-form-submit-job.php#L101
function custom_submit_job_form_fields( $fields ) {
 
	// Here we target one of the job fields (job_title) and change it's label
	$fields = ['job']['job_title']['label'] = "Custom Label";
	
	// And return the modified fields
	return $fields;
}
```

via https://gist.github.com/mikejolley/6960758

View the full list of core fields here: https://github.com/mikejolley/WP-Job-Manager/blob/v1.2.0/includes/forms/class-wp-job-manager-form-submit-job.php#L101