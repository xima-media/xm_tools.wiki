# Show Website Version
To show the version of the sitepackage within backend's header topbar set the TypoScript constant `module.tx_xmtools.settings.sitepackageExtKey` to the extension key of your sitepackage. The version number (taken from ext_emconf.php of the sitepackage) will then be shown left to the bookmarks menu:

![Website Version](Images/be_features_website_version.png)

# Mark header topbar according to application context
To mark the topbar header with colour _darkblue_ for development or _darkred_ for testing/staging context just set the feature switch `module.tx_xmtools.settings.contextBackendMarking = 1` in TypoScript setup.

## ApplicationContext Development

![ApplicationContext Development](Images/be_features_appcontext_dev.png)

## ApplicationContext Testing or Staging

![ApplicationContext Development](Images/be_features_appcontext_staging.png)
