## I do not see the CAPTCHA

Make sure the CAPTCHA - ALTCHA plugin is enabled (published) and its Access is set to Public.

Make sure you have selected the ALTCHA plugin as your CAPTCHA. There are two places to do that. The Global Configuration lets you choose the default CAPTCHA for your site. Each extension's configuration (e.g. component Options, editing a plugin or module, etc) may also let you choose which CAPTCHA to use. Check both places.

Some third party extensions either hardcode which CAPTCHA plugin to use, or use their own CAPTCHA implementation. For example, SP Page Builder has its own implementation of Google reCAPTCHA; it does not use Joomla's CAPTCHA system which is a hard requirement for using this plugin in a Joomla extension.

ALTCHA only works on sites served over HTTPS. If your site is served over plain HTTP, such as a locally hosted site, it won't work. Moreover, some server configurations have the web server serve the site over HTTP to a TLS terminator which applies HTTPS; make sure the TLS terminator forwards the [`X-Forwarded-Proto` HTTP header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Forwarded-Proto) and that your web server is configured to ingest it.

Finally, ALTCHA requires JavaScript to work – proof of work CAPTCHA solutions need to do work on your browser and send the proof of that work back to the server; that's the whole point. Make sure that its JavaScript files are not blocked by your server or server configuration (e.g. a `.htaccess` file), and that your browser is not blocking JavaScript either as a whole or through a third party extension (e.g. NoScript).

## I get "Please make sure the selected Captcha is enabled or the Captcha secret/site key is valid"

ALTCHA is a self-hosted, proof-of-work system. There is nothing to enable, there are no site keys. This message is a dead giveaway that you're not using ALTCHA _at all_.

You are using either the wrong CAPTCHA plugin (Google reCAPTCHA), or a third-party extension which implements its own CAPTCHA solution.

## ALTCHA displays in a third party extension but fails validation

Some third-party extensions submit form data using JavaScript instead of relying on the web browser to handle the form. In some cases, like old RSContact versions, this can lead to a form validation error within the JavaScript code of the third-party extension itself. Nothing is wrong with our code or ALTCHA itself. For more information, please see #7

## Did you copy Joomla's Proof of Work plugin?

No. The CAPTCHA - ALTCHA plugin predates Joomla's CAPTCHA - Proof of Work plugin by several months.

## Why shouldn't I just use Joomla's Proof of Work plugin?

Whether and how Joomla's Proof of Work plugin is maintained depends on two factors: availability of volunteers, and Joomla's backwards compatibility promise. Our plugin does not have such restrictions.

Joomla is developed and maintained by unpaid volunteers. This kind of plugin being more specialised than most of the core code, it has a smaller pool of volunteer developers who can maintain it, with limited time. Therefore, it's anyone's guess how often it will be maintained in the future.

Joomla is bound by its backwards compatibility promise. With extremely rare exceptions regarding major security issues which cannot be overcome otherwise, the ALTCHA PHP library cannot be updated except on a major Joomla release, once every two years. As a result, minor security fixes and new ALTCHA features may not be made available to Joomla's Proof Of Work plugin before the next major version.

Our plugin is developed as part of our commitment to securing our own site, a necessity for doing business. We have a very good incentive to _make time_ for maintaining it, and to keep it up-to-date with all the latest security fixes and feature updates. This makes it far more likely that our plugin will be ahead of Joomla's plugin at any given time.

Ultimately, the choice is yours. If you are okay with running a possibly older version of ALTCHA because you don't want to install yet another third party extension that's okay; we get it. What's important is using a self-hosted Proof Of Work CAPTCHA instead of creating an unnecessary dependency to a third-party CAPTCHA service provider with potentially problematic privacy policies, or not running a CAPTCHA at all with everything that entails.