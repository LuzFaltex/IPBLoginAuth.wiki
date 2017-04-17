Welcome to the WBBLoginAuth wiki!

# Installation
* Download and place the files in a directory called `WBBLoginAuth` in your `/extensions` folder
* Add the following code at the bottom of your [LocalSettings.php](https://www.mediawiki.org/wiki/Special:MyLanguage/Manual:LocalSettings.php):

    wfLoadExtension( 'WBBLoginAuth' );
    $wgWBBDBHost = 'forum_db_host';
    $wgWBBDBUsername = 'forum_db_username';
    $wgWBBDBPassword = 'forum_db_password';
    $wgWBBDBDatabase = 'forum_db_name';
    $wgWBBDBPrefix = 'forum_db_prefix'; // Defaults to an empty string

* **It is _strongly_ recommended that you create a new forum user account for this which has read-only access.**
* Configure as required
* Navigate to Special:Version on your wiki to verify that the extension is successfully installed.

# Configuration
## User groups
By default the extension will set local MediaWiki accounts as (email) confirmed when they are not awaiting validation in WBB. This should watch the Users group (default ID `1`) by default, but this can be changed by assigning a different value `$wgWBBGroupValidating`. The default:

    $wgWBBGroupValidating = 1;

The extension will assign local MediaWiki users to the `sysop` usergroup when they are part of the WBB Administrators group, which has ID `4` by default. The extension provides an array mapping allowing different and/or custom assignments to be made (or none at all given an empty array). This functionality provides support for custom WBB usergroups, as well as custom MediaWiki usergroups. By default:

    $wgWBBGroupMap = array(
        'sysop' => 4
    );

#Account recovery link
As the extension does not currently support account recovery, the account recovery link shown on the MediaWiki login page may be disabled/removed by adding the following line to LocalSettings:

    $wgPasswordResetRoutes = array( 'username' => false, 'email' => false );

# Usage
When a user logs in, the extension will authenticate them through the WBB database and assign them the appropriate usergroups. Beware that these usergroup assignments are stored locally for the MediaWiki instance and will not reflect updates in the WBB installation until the user logs out and in again in MediaWiki. If changes have to be immediate, an administrator should manually update the permissions for the local MediaWiki account.
