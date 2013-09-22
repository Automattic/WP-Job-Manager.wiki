_Simple Paid Listings is a paid plugin for WP Job Manager found here: [http://mikejolley.com/projects/wp-job-manager/add-ons/simple-paid-listings/](http://mikejolley.com/projects/wp-job-manager/add-ons/simple-paid-listings/)_

Using this plugin you can charge a single fee in order to list a job on your site using either Stripe or PayPal to collect the funds.

## Table of Contents  
- [Installation](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#installation)  
- [Setup](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#setup)  
 - [Stripe Checkout](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#stripe-checkout)  
 - [PayPal Standard](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#paypal-standard)  
- [Job Submission Flow](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#job-submission-flow)  
- [Security/HTTPS](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#securityhttps)  
- [Support Policy](https://github.com/mikejolley/WP-Job-Manager/wiki/Simple-paid-listings#support-policy)  

## Installation

To install this plugin, please refer to the guide here: [http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation](http://codex.wordpress.org/Managing_Plugins#Manual_Plugin_Installation)

## Setup

After installation head over to _Job Listings > Settings > Paid Listings_ to configure your paid listings + gateways.

* __Listing Cost__ - Enter the cost of new listings, excluding any currency symbols. E.g. 9.99
* __Currency Code__ - Enter your desired currency. For US Dollars you'd enter 'USD'. For British Pounds Sterling you'd enter 'GBP'. Your chosen gateway (below) must support your chosen currency for it to work!
* __Payment Gateway__ - Choose either 'Stripe Checkout' or 'PayPal Standard' as your chosen gateway. You'll need a merchant account with your chosen gateway.

### Stripe Checkout

#### Settings

* __Test Mode__ - Enable if your Stripe account is in test mode rather than production.
* __Secret Key__ - Integration API Keys are obtained from Stripe. Test mode requires test keys (prepended with sk_test_).
* __Publishable Key__ - Integration API Keys are obtained from Stripe. Test mode requires test keys (prepended with pk_test_).

### PayPal Standard

* __PayPal Email__ - Your sellers PayPal email address.
* __PayPal Identity Token__ - Optionally (but recommended) enable "Payment Data Transfer" (Profile > Website Payment Preferences) and then copy your identity token here. This will allow payments to be verified without the need for PayPal IPN.
* __PayPal Sandbox__ - Enable PayPal Sandbox (used for testing). No live payments are taken when sandbox is enabled.

## Job Submission Flow

Up to the point of previewing your job, the flow is the same. However, on the preview page you will notice that the 'confirm' button is renamed to 'pay for listing'. This is where the magic happens.

### With Stripe Checkout

Clicking "pay for listing" will open the Stripe Checkout modal and prompt the user for payment.

![The payment window](http://mikejolley.com/wp-content/uploads/2013/07/Screen-Shot-2013-07-11-at-18.53.27-560x554.png)

Once submitted, the page will automatically proceed. On successful payment the job will be marked paid and live/awaiting admin approval (depending on your  settings). On failure, the preview page will be shown again with an error message letting the user retry if they wish.

### With PayPal Standard

Clicking "pay for listing" will redirect the user straight to the PayPal payment page off-site. After payment the user can click to be redirected back, or you can setup "auto-return" in your paypal account should you wish to do so.

Upon return, the confirmation page will be displayed. If you configured "Payment Data Transfer" in the settings, the job should be marked paid immediately. Otherwise, the paypal IPN should be used and paypal will notify your site of payment.

PayPal IPN can fail in some hosting environments due to pluguins, blocked ports and firewalls - "Payment Data Transfer" is recommended as it can be more reliable.

## Security/HTTPS

If using Stripe Checkout, even though credit card details are never stored or transmitted directly from your server (stripe.js hashes them) it is still recommending that you setup your Job Submission page to be served over HTTPS.

[WordPress HTTPS plugin](http://wordpress.org/plugins/wordpress-https/) will help you do this - its an excellent plugin which can make any WordPress page secure (you'll of course still need to buy and setup an SSL certificate from your hosting provider).

## Support Policy

I will happily patch any confirmed bugs with this plugin, however, I will not offer support for:

1. Customisations of this plugin or any plugins it relies upon
2. Conflicts with "premium" themes from ThemeForest and similar marketplaces (due to bad practice and not being readily available to test)
3. CSS Styling (this is customisation)

If you need help with customisation you will need to find and hire a developer capable of making the changes.