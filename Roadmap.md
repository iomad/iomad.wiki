The following are features and changes that are actively planned for “near” future versions of Iomad.

# Iomad Dashboard

Iomad currently has a custom Dashboard in addition to Moodle's core dashboard. This is created during the installation process. In may ways this is superfluous. The plan is to simplify the Iomad administration functionality and integrate it into the standard Moodle Dashboard

* Create a new block combining the current Iomad admin block with the reports block (all Iomad administration to be accessed via the same block). This will be broadly similar in appearance and functionality but will have more javascript functionality for a better user experience. The reports will be added to a new tab rather than having a separate block. (Issues [#875](https://github.com/iomad/iomad/issues/875))
* Create upgrade scripts to add the new block to all users' Dashboards (it will only appear for users with appropriate capabilities) and completely remove the existing Iomad Dashboard
* Remove the Iomad block that links to the Iomad Dashboard and the navigation link (in the Iomad theme).
* Add the Iomad Dashboard block as a default block for new accounts (this is hardcoded in Moodlee unfortunately)
* Iomad plugins should be able to appear on the dashboard using functions within the plugin. Currently, the Iomad Dashboard functions are hardcoded. Suggest removing this and adding a function in the plugin's lib.php to configure menu access. Advantage is that custom Iomad plugins can be added and will appear in the menu automatically. This will also allow reports to work more sensibly rather than matching on the name as is the case at the moment.
 
# Update Iomad plugin's UI

Many Iomad plugins were written some time ago and are not using current Moodle standards. Start the process to…

* Move to up-to-date renderers and mustache templates
* Convert any javascript to AMD modules
* Convert any YUI to JQuery
* Convert any AJAX calls to use Moodle's core Ajax library. This also involves providing a web service for the server side of the ajax call. 

# Privacy API / GDPR

* Implement the new privacy API for all Iomad plugins

# Help with this page

* Help link at the bottom of every page should redirect to the Iomad wiki for Iomad pages. Iomad pages will then have appropriate help. None Iomad pages will be handled by original Moodle help pages. This will require adding some “intelligence” to that link in the Iomad theme renderers.  

# More comprehensive logging/events

* Audit all actions in Iomad that do not currently get logged or generate events. Add these events to the plugins. 

# Ecommerce integration

* Provide a “standard” Wordpress/eCommerce solution that integrates with Iomad, is reasonably easy to install and works “out of the box”. 
* Theme related settings (e.g. company logo and colours) should also apply to the Wordpress theme. There should be visual consistency. 
* Consider deleting existing eCommerce UI in favour of above or simplify as possible entry-level solution for simple requirements. 

# Company import/export and delete

* Provide a means to export a complete company with all associated data and re-import it. 
* Provide a means to completely delete a company
* Some consideration must be given to both of the above also including company courses and users (perhaps optional)

# Testing

* Add Behat tests and PHP Unit tests to all Iomad plugins to cover all basic functionality. 
* Note, some work has been completed to allow core Moodle tests to run in Iomad and this already involves a number of customised tests and a non-standard test schedule. 
* Complete admin tool to generate a complete set of test data. Investigate how this might be used to generate testing data. 

# Reports

* Improve/refactor all reports
* Separate functionality and use templates where possible. 

# Registration

* Add an option in the Iomad admin block to register the site with ELD (for support announcements etc.). Add (not too intrusive) "nag" message somewhere. 

