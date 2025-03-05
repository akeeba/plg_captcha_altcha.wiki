# CAPTCHA - ALTCHA

Joomla! plugin to implement [ALTCHA](https://altcha.org), the Open Source, proof-of-work, self-hosted CAPTCHA alternative.

🇪🇺 Made in the European Union

## What is this?

This is a Joomla! CAPTCHA plugin which implements the self-hosted, Open Source [ALTCHA](https://altcha.org) alternative to CAPTCHA.

Unlike regular CAPTCHA solutions, it does not require your users to solve puzzles, identify blurry photos, or read distorted text. It uses JavaScript and cryptography to prove that it's running on a real browser, which strongly implies there's a real person on the other end. This method of verification is called Proof-of-Work.

The version of ALTCHA we use in this plugin is **self-hosted** and **Open Source** which means that it does not connect to a third party server, you do not have to pay to use it, and does not set third party cookies. It is fully GDPR-compliant, and does not require a cookie banner on your site. Moreover, it's WCAG 2.2 compliant, meaning it meets and surpasses the requirements of accessibility legislation in most jurisdictions.

Please note that this plugin does not support the hosted, paid ALTCHA service. Moreover, it does not support the hosted, paid service's anti-spam solution. This plugin will only ever implement the self-hosted, Open Source ALTCHA variant. Thank you for your understanding.

## Effectiveness compared to other CAPTCHA systems

There are three kinds of spam submissions you will encounter on your site:

1. Unsophisticated bots which try to submit spam into every form they find.
2. Sophisticated bots using browser automation to submit spam.
3. Real people submitting spam.

ALTCHA will deal with the first kind of attacks thoroughly, and stop a large number of the second kind of attacks. Other CAPTCHA systems, such as reCAPTCHA or hCAPTCHA, will also stop all attacks of the first kind, and stop more (but not all) attacks of the second kind.

The third kind of attacks cannot be stopped. After all, the objective of a CAPTCHA is to tell when there's a human on the other end.

The benefit of using ALTCHA over another CAPTCHA system is that it _doesn't annoy your users_. The price you pay for other CAPTCHA systems stopping a slightly bigger number of spam submissions is that the CAPTCHA becomes very intrusive. You have to move your mouse around, use [one of a few specific browsers](https://www.theregister.com/2025/03/04/cloudflare_blocking_niche_browsers/), solve puzzles, squint at blurry photos, or try to divine what some kind of distorted text looks like. In other words, you end up turning away a lot more legitimate users than you turn away bots. On top of that, most other CAPTCHA systems are non-compliant with privacy legislation like the EU GDPR, or require disclosure and consent. They also tend to have a terrible track record with regards to accessibility; hCAPTCHA, for example, requires going through an onerous identity check process if you have accessibility requirements which prevent you from using their regular interface (there is, indeed, no accessible version of it).

In the end of the day, you have to ask yourself one question: “Is it okay for me to infuriate, discriminate against, inadvertently spy on, and turn away legitimate users just to reduce spam submissions by a barely statistically significant amount?”. If the answer is no, then you need to use ALTCHA.

## Disclaimer

Akeeba Ltd is not affiliated with ALTCHA and its makers. We have created this plugin because _we need it for our sites_, and made it free of charge and Open Source out of a sense of community.

## License

CAPTCHA - ALTCHA plugin for Joomla!

Copyright (C) 2025 Akeeba Ltd

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see [http://www.gnu.org/licenses/](http://www.gnu.org/licenses/).