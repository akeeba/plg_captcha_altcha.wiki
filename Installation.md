## Installation

Download the ZIP file of the extension from the [Releases page](https://github.com/akeeba/plg_captcha_altcha/releases/latest) of the GitHub repository.

Go to your site's administrator backend and log into it using a Super User account.

Go to System, Install, Extensions, Upload Package File.

Click the button labelled “or browse for file”, and select the ZIP file you downloaded.

After the upload and installation is done, go to System, Manage, Plugins and find the “CAPTCHA - ALTCHA” plugin.

Click on “CAPTCHA - ALTCHA” and set Status to Enabled. Make sure that Access is set to Public. Click on the button labelled “Save & Close” on the toolbar.

Go to System, Setup, Global Configuration.

Click on the Site tab, and set Default Captcha to “CAPTCHA - ALTCHA”. Then, click on the toolbar button labelled Save & Close.

**If you have extensions where a non-default CAPTCHA plugin was selected** you will need to go to each extension's configuration and select the “CAPTCHA - ALTCHA” plugin. Keep in mind that all Joomla! core extensions, and many third party extensions, with user-facing forms support custom CAPTCHA plugins.

## Uninstallation

Go to your site's administrator backend and log into it using a Super User account.

Go to System, Manage, Extensions.

Find and select the “CAPTCHA - ALTCHA” plugin, then click the toolbar button labelled Actions and select Uninstall.

Remember to change your default CAPTCHA in your Global configuration and various extensions as explained in the installation steps above.