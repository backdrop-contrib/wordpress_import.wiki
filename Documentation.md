Features
--------
 - Batch processing
 - XML stream-based processing allowing large blogs to be imported
 - Selectable content type and language for imported posts and pages
 - Possibility to disable importing of comments, categories and tags, and trackbacks
 - Possibility to preserve links using path aliases or redirects
 - Possibility to transfer images referenced in the posts into Backdrop
 - Skips already imported posts (new comments are still imported)


USAGE
-----

In WordPress :

 * Go to the administration zone of your blog
 * In the "Tools" menu, click "Export"
 * Using the drop-down menu, choose which authors to export
 * Click the button "Download Export File"
 * Save the generated *.xml file on your computer

If you have difficulty obtaining the WXR file from your WordPress installation, 
please refer to the WordPress documentation.

In Backdrop :

 * Before installing this module it is very strongly recommended to make a 
   backup of your Backdrop database.
 * Install this module using the official Backdrop CMS instructions at
  https://backdropcms.org/guide/modules
 * Log in to your site as super user (first user created in Drupal)
 * Activate the module in the administration page
 * Click on the new menu "Administration > Content > Wordpress Import"
 * Click "Browse..." then select the file WXR previously downloaded from 
   WordPress
 * Click "Next"
 * Choose the desired options to configure the import process
 * Click "Next"
 * Depending on the options chosen, there may be other option forms presented 
   to you
 * When the import process is fully configured, review your options and click 
   "Finish"
 * Posts that were previously imported will not be imported again, but new
   comments on old posts will be imported
 * A summary of the imported objects is displayed at the end of the process
