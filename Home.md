#CerTRT-Moodle documentation#

CerTRT is a Moodle plugin, based on Mark Nelson's [Certificate](https://moodle.org/plugins/mod_certificate). We've added a new layout which includes a second page, meant to be printed on the back of the certificate.

Main new features:
* A new panel where you can customize the certificate second page
* Option to automatically print subjects and workload in the second page
* Also included is a new layout which supports these new features

## Installation ##

To install the plugin, download or clone the repository and zip it. In Moodle 3.0+, you can then install the plugin in  _Administration Module > Plugins > Add a Plugin_

## Settings ##

When adding a certificate to your course, you can customize its contents in the setting tab:
* **General** - Edit certificate name and description here.
* **Issue options** - Set e-mail options and how the certificate will be sent and stored.
* **Text options** - Here you can edit most of the text that will appear on the certificate. This is also where you can customize the certificate back-page.
* **Design options** - Here you can edit the look of the certificate: borders, signatures, portrait/landescape orientation and other options

## Customizing the backpage ##

You can customize the backpage in the **Text options** tab, in settings of each individual certificate. It will open a simple rich text box where you can enter the details of your certificate:
![](https://moodle.org/pluginfile.php/50/local_plugins/plugin_screenshots/1760/certrt_back.png)

Also under the **Text options** tab, you can choose to print the subjects of the course, their teachers and workload.