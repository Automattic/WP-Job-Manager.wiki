<table>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_info.png" /></th>
<td style="vertical-align:middle;">
<strong>WooCommerce Paid Listings</strong> is a plugin for <strong>WP Job Manager 1.2+</strong> which lets you purchase job packages (as products) which are then used to post job listings. <a href="http://mikejolley.com/projects/wp-job-manager/add-ons/woocommerce-paid-listings/">Read more here.</a>
</td>
</tr>
<tr>
<th style="vertical-align:middle;"><img src="http://mikejolley.com/wp-content/uploads/2013/09/github_download.png" /></th>
<td style="vertical-align:middle;">
<a href="http://gum.co/woocommerce-paid-listings"><strong>Download/Purchase</strong> for $39.</a>
</td>
</tr>
</table>

## Table of Contents  
- [Installation](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#installation)  
- [Setting up products for job packages](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#setting-up-products-for-job-packages)
- [Job Submission Flow](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#job-submission-flow)
- [Changes to WC Checkout Flow](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#changes-to-wc-checkout-flow)
- [Post-Checkout Actions](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#post-checkout-actions)
- [Viewing Purchased Job Packages](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#viewing-purchased-job-packages)
- [Advanced: Overriding Templates](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#advanced-overriding-templates)
- [Support Policy](https://github.com/mikejolley/WP-Job-Manager/wiki/WooCommerce-Paid-Listings#support-policy)

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Setting up products (for job packages)

After installation the first thing you'll need to do is setup some products in WooCommerce which job submitters can purchase.

1. Create a new product
2. Select the 'job package' product type
3. Enter price etc as usual. Job Package products can be free or paid - your choice!
4. Job Package specific options are as follows:</br>![Product options](http://mikejolley.com/wp-content/uploads/2013/09/Screen-Shot-2013-09-22-at-12.37.28.png)
 - Job listing limit - How many job listings this package lets you create once purchased
 - Job listing duration - How long job listings last (in days) before expiring when using this package
 - Feature job listings? - Whether or not job listings should be featured when using this package
5. Publish the product

The published package will then be available during job submission.

## Job Submission Flow

WC Paid Listings will change the job submission process slightly to add the required purchase/job pack steps. This is how it should happen:

1. User fills in the job submission form as normal
2. User previews the job as normal
3. In the preview header, rather than a 'submit' button, a 'choose package' button will be shown: <br/>![Choose package button](http://mikejolley.com/wp-content/uploads/2013/09/Screen-Shot-2013-09-22-at-12.08.38.png)
4. When clicked, the choose a package screen will be displayed. This page lists all **Job Package products** and **previously purchased active job packs**: <br/>![Job Pack Selection](http://mikejolley.com/wp-content/uploads/2013/09/Screen-Shot-2013-09-22-at-12.24.56.png)
5. User chooses a package and clicks submit.
 - If this is a new package, it will be added to the WooCommerce cart, referencing the Job ID. Once paid for, the job will be approved and the package assigned to the user.
 - If this is a package that has already been purchased, the job will be submitted right away.

## Changes to WC checkout flow

Since Job Packages need to be assigned to a user, WC checkout will **force registration**. Guest purchases are not allowed.

## Post-checkout actions

After checkout, the job will only be approved/pending approval after payment this includes orders with status:

1. Processing
2. Completed
3. On-hold

If the order is unpaid, or isn't one of these statuses, the job will not be approved without admin intervention.

## Viewing purchased Job Packages

Users can view their purchased/active job packs on their 'My Account' page. It will show the main highlights of each pack as well as jobs remaining.

![My Packages](http://mikejolley.com/wp-content/uploads/2013/09/Screen-Shot-2013-09-22-at-12.21.59.png)

## Advanced: Overriding Templates

The following template files are included with this plugin:

Template File Name | Purpose
--- | ---
my-packages.php | A tabular list of packages a user has bought - shown on the 'my account' page
package-selection.php | A list of radio buttons to select a package

To override these templates, copy them to `yourtheme/job_manager_wc_paid_listings/`

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.