=== HubChat Live Chat ===
Plugin Name: HubChat Live Chat
Plugin URI: https://hubchat.ir
Contributors: psdk1234
Tags: chat, chat widget, customer support, live chat, woocommerce
Requires at least: 5.7
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.2.7
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Live chat widget for your site, with one shared inbox for Telegram, WhatsApp, Instagram, Bale, Rubika and Eitaa. AI replies and mobile apps.

== Description ==

HubChat is a shared inbox for customer conversations. This plugin adds the HubChat live chat widget to your WordPress site without editing theme code. Messages from your visitors land in the same inbox as your messenger channels, and your team answers everything from one place.

**One inbox, every channel**

* Website chat widget (this plugin)
* Telegram, WhatsApp, Instagram, Bale, Rubika and Eitaa
* Mobile app SDK for Android, iOS, Flutter and React Native

Every conversation shows the customer, their full history and the teammate who owns it. Which channels you can connect depends on your HubChat plan.

**Answer from anywhere**

Your team replies from the HubChat web panel in any browser, with nothing to install. Operators can also answer from the HubChat apps for iOS and Android.

**Built for support teams**

* Assign each conversation to a teammate, so two people never answer the same customer
* Internal notes that customers never see
* Tags, departments and transfers between departments, with the full history
* Canned responses: type "/" and pick a ready-made answer
* Working hours and an offline message
* Customer satisfaction survey (CSAT) after a conversation
* First response time and team reports
* Knowledge base search inside the widget

**AI assistant**

* Auto-reply bot that answers from your own knowledge base: off, outside working hours only, or always
* Hands the conversation to a human when it cannot find an answer
* Suggested replies, conversation summaries and automatic topic insights for your team
* Tone rewriting, translation and voice message to text

AI usage is billed by consumption in your HubChat account. When the balance runs out, the bot pauses and your operators carry on as usual.

**The widget**

The look and features of the widget are managed in your HubChat panel and applied automatically:

* Brand color, logo, launcher text, icon and position
* Team avatars and who is online
* Icons for the messengers you have connected
* File and image sharing
* Links to your other channels

**Plugin settings**

* Show or hide the widget on mobile devices
* Show the widget only to logged-in users
* Exclude specific posts or pages
* `[hubchat_button]` shortcode and `#hubchat` links to open the chat
* Identify logged-in users and WooCommerce customers in your inbox
* `hubchat_live_chat_should_render` filter for developers

A HubChat account is required, and a free trial is available. Some features depend on your plan.

= External services =

This plugin connects to the HubChat service (https://hubchat.ir) to show the chat widget. A HubChat account and a widget key are required.

When the widget is enabled, every front-end page loads the script https://widget.hubchat.ir/widget.js. The script loads the widget settings and, when a visitor opens the chat, the chat window from widget.hubchat.ir. The messages and files a visitor sends, and the page address they chat from, are sent to HubChat so your team can answer them. While the widget is on, HubChat also records the pages a visitor opens on your site and the site they came from. When a visitor sends a message, their IP address, device type and model, operating system, browser, screen size, language and time zone are sent too and shown to your team; the IP address and device details are erased 90 days after the last visit. No data is sent while the widget key is empty or the widget is disabled.

For logged-in users and WooCommerce customers, the plugin also sends their name, email, phone, address, order count and total spent to HubChat, signed with your identity secret, so your team can see who they are talking to. Signing out clears that user's chat from the browser.

* Terms of service: https://hubchat.ir/terms
* Privacy policy: https://hubchat.ir/privacy

== Installation ==

1. Install the plugin from Plugins > Add New, or upload the zip file, and activate it.
2. In your HubChat panel, open Channels > Website chat widget and copy the widget key (hc_...).
3. Go to Settings > HubChat, paste the key and save.

Don't have a HubChat account yet? Create one at https://hubchat.ir.

== Frequently Asked Questions ==

= Do I need a HubChat account? =
Yes. The plugin shows the HubChat widget on your site, and the conversations are handled in your HubChat account. A free trial is available.

= Which messengers can I connect? =
Telegram, WhatsApp, Instagram, Bale, Rubika and Eitaa, next to your website chat. Which ones you can use depends on your HubChat plan. You connect them in your HubChat panel, not in WordPress.

= Can my team reply from a phone? =
Yes. HubChat has apps for iOS and Android for operators. The web panel also works in any mobile or desktop browser.

= Where do I change the widget's color, text or icon? =
In your HubChat panel, under the website chat widget settings. Changes appear on your site automatically.

= Does the widget slow down my site? =
No. The script loads asynchronously, and the chat window is only loaded on the first interaction or when the browser is idle.

= Can I open the chat from my own button? =
Yes. Use the `[hubchat_button text="Talk to us"]` shortcode, or link to `#hubchat`.

= Does it work with WooCommerce? =
Yes. Logged-in users and WooCommerce customers are identified in your HubChat inbox, so your team sees who they are talking to along with their order count and total spent.

= Can I add chat to my mobile app too? =
Yes. HubChat has an SDK for Android, iOS, Flutter and React Native. Conversations from your app arrive in the same inbox.

== Screenshots ==

1. Plugin settings: paste your widget key and choose where the widget appears.
2. The chat widget on your site.
3. The chat window opened by a visitor.
4. The shared inbox in the HubChat panel: website chat, Telegram, Bale, Rubika and more in one place.

== Links ==

Website: https://hubchat.ir

== Changelog ==

= 1.2.7 =
* The widget key is added only to the widget script tag, so other scripts stay untouched.
* The "settings saved" notice is shown once.
* External services section now covers the visitor's device details and IP address.

= 1.2.6 =
* Updated plugin description, banner and screenshots.
* External services section now covers the user data sent for logged-in users.

= 1.2.5 =
* Updated plugin description, banner and screenshots.
* External services section now covers the user data sent for logged-in users.

= 1.2.4 =
* Fix Some Bugs

= 1.2.3 =
* Updated plugin description, banner and screenshots.
* External services section now covers the user data sent for logged-in users.

= 1.2.2 =
* Added banner and screenshots.

= 1.2.1 =
* Translations are provided through translate.wordpress.org.
* Corrected the plugin contributor list.

= 1.2.0 =
* Logged-in users and WooCommerce customers are identified to HubChat (name, email, phone, address, order count, total spent), signed with the identity secret. Developers can extend the data with the hubchat_live_chat_user filter.
* Signing out clears the chat of that user from the browser.

= 1.1.3 =
* Plugin URI points to the plugin guide.

= 1.1.2 =
* Tested with WordPress 7.1.
* Load the bundled translation only when WordPress has not loaded one.
* Versioned widget script URL.

= 1.1.1 =
* Documentation updates.

= 1.1.0 =
* Display settings: mobile, logged-in users only, excluded pages.
* `[hubchat_button]` shortcode and `#hubchat` links.
* Persian (fa_IR) translation.

= 1.0.0 =
* First release.

== Upgrade Notice ==

= 1.2.7 =
Fixes a script tag conflict and a repeated notice in the settings page.

= 1.2.6 =
Documentation, banner and screenshots only. No code changes.