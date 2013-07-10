## Actions

* `job_manager_job_listing_data_start` and `job_manager_job_listing_data_end` - Used in the admin writepanel for adding your own options.
* `job_manager_save_job_listing` - Triggered on save.
* `job_manager_my_job_do_action` - handles actions on the job dashboard. Passed the name of the action and the job id.
* `job_manager_job_submitted_content_{status}` - Controls the text output on the confirmation page after job submission, based on status. Used if a plugin adds custom statuses.
* `submit_job_form_job_fields_start` and `submit_job_form_job_fields_end` - before and after the job fields on the job submission form.
* `submit_job_form_company_fields_start` and `submit_job_form_company_fields_end` - before and after the company fields on the job submission form.
* `submit_job_form_disabled` - Content on the job submission form when the form is disabled due to user permissions.

## Filters