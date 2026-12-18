=== [凹凸曼]同步图片附件到腾讯云COS ===
Contributors: apoyl
Donate link:
Tags: COS, Tencent Cloud, Object Storage, Cloud Storage, Sync Attachments, Sync Images, Backup Images
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.4.0
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Design philosophy: This plugin is green and pollution-free. It does not modify the original system's database image paths, preventing issues if cloud storage fails, network connectivity is lost, or if you no longer want cloud storage. You can deactivate the plugin at any time.
With one-click synchronization, your website images and attachments are automatically synced to Tencent Cloud Object Storage (COS), separating images/attachments from website code and diverting traffic for faster website loading speeds.

== Description ==

Design philosophy: This plugin is green and pollution-free. It does not modify the original system's database image paths, preventing issues if cloud storage fails, network connectivity is lost, or if you no longer want cloud storage. You can deactivate the plugin at any time.
With one-click synchronization, your website images and attachments are automatically synced to Tencent Cloud Object Storage (COS), separating images/attachments from website code and diverting traffic for faster website loading speeds.

## Feature Overview

* Supports manual and automatic synchronization of images and attachments to Tencent Cloud Object Storage COS (Automatically sync images and attachments to Tencent Cloud Object Storage COS)

* Supports custom regions, e.g., Beijing ap-beijing, Shanghai ap-shanghai, Chengdu ap-chengdu, Hong Kong (China) ap-hongkong, Singapore ap-singapore, Mumbai ap-mumbai, etc.

* Supports custom bucket names

* Supports one-click synchronization of both new and old website images and attachments from the admin panel

* Supports automatic synchronization of uploaded images and attachments to the cloud; real-time sync to Tencent Cloud Storage upon upload, no manual intervention needed+

* Supports switching back to your own website domain for access at any time, preventing issues if Tencent Cloud fails, network problems occur, or if you simply wish to stop using cloud storage. You can switch back anytime.

* Supports access domains

* Supports custom CDN acceleration domains

* Supports debugging functionality for easy error checking

* Compatible with [One-Click WeChat Article Grabber](https://wordpress.org/plugins/apoyl-grabweixin/), automatically syncing captured images to Qiniu Cloud

* Supports changing the Media Library path to the CDN acceleration domain. Note: Once enabled, the image paths in the admin Media Library will be changed to the custom access domain or CDN acceleration domain specified above. This means the domain path for images/attachments inserted into posts becomes fixed and irreversible, and frontend traffic can no longer switch back to local. Please be aware!


== Installation ==

This section describes how to install the plugin and get it working.

e.g.

Upload the apoyl-tencentcos folder to the /wp-content/plugins/ directory

Activate the plugin through the 'Plugins' menu in WordPress

Method 1:
Go to Plugins -> Add New in your website admin area, search for: "Aotuman", find the plugin "Auto Sync Tencent Cloud Object Storage COS", and install it.

Method 2:

Upload the apoyl-tencentcos folder to your site's /wp-content/plugins/ directory for installation.

Activate the plugin through the WordPress 'Plugins' menu.

== Frequently Asked Questions ==

= Does the WordPress site need normal access to Tencent Cloud Object Storage COS? =
Yes, of course.
= How to use? =
After activating this plugin, you need to go to [the Tencent Cloud Object Storage Service console](https://cloud.tencent.com/act/cps/redirect?redirect=10042&cps_key=0c3e55bda1e38a611de785d0cb6a8972). In the top right corner, select your nickname -> Access Management -> Access Keys -> API Key Management to obtain your accessid/secretkey, then fill them into the plugin's settings in the admin area.
= How to contact me? =
QQ: 3201361925 E-mail: 3201361925@qq.com

== Screenshots ==

Screenshot of images and attachments in the Tencent Cloud console.

Screenshot of the one-click synchronization feature in the admin area.

Screenshot of the plugin's admin management page.

== Changelog ==
= 2.4.0 =

Tested with WordPress 7.2.

= 2.3.0 =

Fixed potential issues.

Added feature to change Media Library path to CDN acceleration domain. Note: Once enabled, the image paths in the admin Media Library will be changed to the custom access domain or CDN acceleration domain specified above. This means the domain path for images/attachments inserted into posts becomes fixed and irreversible, and frontend traffic can no longer switch back to local. Please be aware!

= 2.2.0 =

Added multilingual support.

Fixed compatibility for WP 6.7.

= 2.1.0 =

Compatible with WP 6.7.

= 2.0.0 =

Fixed potential issues.

= 1.9.0 =

Supports WP 6.6.

= 1.8.0 =

Compatible with WP 6.5.

= 1.7.0 =

Compatible with WP 6.4.

= 1.6.0 =

Added control for syncing thumbnail images.

= 1.5.0 =

Fixed potential issues.

Added compatibility with One-Click WeChat Article Grabber, automatically syncing captured images to Qiniu Cloud.

= 1.4.0 =

Compatible with WP 6.3.

= 1.3.0 =

Added debug functionality.

Added test compatibility for WP 6.1.

= 1.2.0 =

Supports automatic synchronization of uploaded images and attachments to the cloud.

Supports custom CDN acceleration domains.

Supports access domains.

= 1.1.1 =

Updated relevant information.

= 1.1.0 =

Supports automatic synchronization of attachments to the cloud.

Ensures that deactivating the plugin in the future will not affect original image paths—green and pollution-free (Prevents issues if cloud storage fails or you switch to another cloud provider; you can deactivate the plugin anytime).

Compatible with lower versions.

= 1.0.0 =

Supports syncing images and attachments to Tencent Cloud Object Storage COS.

Supports custom regions, e.g., Beijing ap-beijing, Shanghai ap-shanghai, Chengdu ap-chengdu, Hong Kong (China) ap-hongkong, Singapore ap-singapore, Mumbai ap-mumbai, etc.

Supports custom bucket names.

Supports one-click synchronization of website images and attachments from the admin panel.

Updated relevant files.

== Upgrade Notice ==
None