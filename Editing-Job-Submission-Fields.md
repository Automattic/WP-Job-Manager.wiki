Editing job submission fields is possible via the `submit_job_form_fields` filter. Adding some code to your theme **functions.php** will allow you to edit various fields, or add new ones. See the below example which demonstrates how to change a field's label:

```php
// Add your own function to filter the fields
add_filter( 'submit_job_form_fields', 'custom_submit_job_form_fields' );
 
// This is your function which takes the fields, modifies them, and returns them
// You can see the fields which can be changed here: https://github.com/mikejolley/WP-Job-Manager/blob/v1.2.0/includes/forms/class-wp-job-manager-form-submit-job.php#L101
function custom_submit_job_form_fields( $fields ) {
 
	// Here we target one of the job fields (job_title) and change it's label
	$fields['job']['job_title']['label'] = "Custom Label";
	
	// And return the modified fields
	return $fields;
}
```

via https://gist.github.com/mikejolley/6960758

View the full list of core fields here: https://github.com/mikejolley/WP-Job-Manager/blob/v1.2.0/includes/forms/class-wp-job-manager-form-submit-job.php#L101

## Editing the meta fields in admin
Fields in admin are of similar structure and can be edited using the 'job_manager_job_listing_data_fields' filter. Each field takes a label, placeholder, type and description arguments.

## Step by step example - adding a salary field

### 1. Add the field to the frontend

Open up your theme functions.php field and create a function to append a new field to the jobs section. First hook it in:

```
add_filter( 'submit_job_form_fields', 'frontend_add_salary_field' );
```

Then write the function:

```
function frontend_add_salary_field( $fields ) {
    $fields['job']['job_salary'] = array(
        'label'       => __( 'Salary', 'job_manager' ),
        'type'        => 'text',
        'required'    => true,
        'placeholder' => '',
        'priority'    => 7
    );
    return $fields;
}
```

This adds a required salary field at the bottom of the jobs form.

### 2. Make the field save

You'll need one more function hooked into to save the new field's data:

```
add_action( 'job_manager_update_job_data', 'frontend_add_salary_field_save', 10, 2 );
```

The function will update the post meta:

```
function frontend_add_salary_field_save( $job_id, $values ) {
    update_post_meta( $job_id, '_job_salary', $values['job']['job_salary'] );
}
```

### 3. Add the field to admin

Again in theme functions, hook it in:

```
add_filter( 'job_manager_job_listing_data_fields', 'admin_add_salary_field' );
```

Then write your function:

```
function admin_add_salary_field( $fields ) {
    $fields['_job_salary'] = array(
        'label'       => __( 'Salary', 'job_manager' ),
        'type'        => 'text',
        'placeholder' => '',
        'description' => ''
    );
    return $fields;
}
```

Note, the field name is prepended with a '_'. This is because Job Manager makes your new fields hidden meta by prepending theme. This is normal.

Thats all there is to it.