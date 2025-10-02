Browser Extension Audit
Overview

This project demonstrates how to identify, review, and remove suspicious browser extensions to improve privacy, security, and browser performance. It highlights the risks of malicious extensions and provides a documented process for safe extension management.

Objective

Learn to spot potentially harmful browser extensions.

Understand permissions and risks associated with extensions.

Remove suspicious or unused extensions.

Improve browser security and performance.

Tools Used

Browser: Google Chrome

Built-in Extension Manager (chrome://extensions/)

Chrome Web Store for extension verification

Steps Performed

Opened Chrome Extension Manager.

Reviewed all installed extensions (name, version, description, developer).

Checked each extension’s permissions, site access, and potential risks.

Verified extension authenticity using Chrome Web Store.

Identified extensions with excessive/unnecessary permissions.

Removed suspicious extensions.

Restarted the browser and observed performance improvements.

Researched how malicious extensions can harm users (data theft, pop-ups, redirects).

Extensions Audited
Extension Name	Permissions / Notes	Status
FoxyProxy (9.2)	Full access to all websites, manage downloads, notifications. Can intercept traffic and record history.	⚠️ Suspicious – Optional
Free VPN for Chrome – VPN Proxy VeePN (3.7.2)	Full access to all websites, manage apps/extensions/themes, change privacy settings.	❌ Removed
Google Docs Offline (1.96.1)	Limited to Google Docs/Drive only. Official Google extension.	✅ Safe
K7 Webprotection (5.3)	Can read browsing history, communicates with native app, blocks malicious sites.	✅ Safe
Extensions Removed
Extension Name	Reason for Removal	Action Taken
Free VPN – VeePN	Excessive permissions, privacy risks	Removed
FoxyProxy	Full traffic access; risky if unused	Disabled / Removed (if not required)
Results

Safe extensions retained.

Suspicious extensions removed or flagged.

Browser performance improved and privacy risks reduced.

Screenshots

Extension List Screenshot:

Shows all installed extensions in Chrome.

Individual Extension Details:

FoxyProxy – permissions & site access

VeePN – permissions & site access

Google Docs Offline – permissions

K7 Webprotection – permissions

(Insert screenshots in /screenshots folder for clarity.)

Conclusion

This audit shows the importance of regularly reviewing browser extensions. Trusted extensions like Google Docs Offline and K7 Webprotection are safe, while others (VeePN, FoxyProxy) may pose significant privacy or security risks. Removing unused or suspicious extensions minimizes threats such as data theft, redirects, and traffic hijacking.

How to Use

Clone this repository:

git clone https://github.com/YourUsername/browser-extension-audit.git


Open README.md for full audit report.

Follow the steps to audit your own browser extensions.

License

This project is open source and available under the MIT License.
