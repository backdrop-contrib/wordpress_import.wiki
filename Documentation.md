Features
--------
 - Batch processing
 - XML stream-based processing allowing large blogs to be imported
 - Selectable content type and language for imported posts and pages
 - Possibility to disable importing of comments, categories and tags, and trackbacks
 - Possibility to preserve links using path aliases or redirects
 - Possibility to transfer images referenced in the posts into Backdrop
 - Skips already imported posts (new comments are still imported)
 - Recognizes and imports multilingual WP-Sites translated with the Stella Plugin. If desired nodes, the responding menu entries and redirects are created in the right languages.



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
 * Activate the module in the administration page
 * If you want to import a multilingual WP-Site, create and enable the languages in Backdrop und set your default language.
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

Known Issues
------------

 - No rollback if something wrong happens. You must make a backup of your
   database before importing a blog. You can use an extra module such as "Backup
   and Migrate" to easily backup your Drupal database.
 - User passwords aren't transferred from WordPress, a password for new users
   must be set after importing. This is a limitation of the WordPress WXR export
   format.
 - Blogroll isn't imported because it isn't included in the WXR export file
   created by WordPress. However, you can find instructions on how to export
   your site's blogroll as an OPML file : http://codex.wordpress.org/FAQ_Working_with_WordPress#How_do_I_import_links_.28blogroll.29_from_another_WordPress_blog.3F

   This OPML file can then be imported into Drupal through a module such as
   Feeds : http://drupal.org/project/feeds
 - Special WordPress tags such as [video] and [caption] are not automatically
   translated into HTML
 - Password-protected posts are imported as unpublished nodes. This function can
   be replicated using this module : http://drupal.org/project/protected_node
 - WordPress redirects, attachments and custom fields are not imported, patches
   welcome.
