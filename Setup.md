Setup
1. Enable Meraki API access, store your api key somewhere safe.  https://documentation.meraki.com/zGeneral_Administration/Other_Topics/The_Cisco_Meraki_Dashboard_API
2. Configure information in config.json, or use the config generator. There is an example config as well.
3. Configure the email you want to recieve alerts in webhook.php on the line:
`$myEmail = "yourname@website.com";`
4. Choose and enter a password to use as a "shared secret" for authenticating alerts on the line: `$sharedSecret = "somePassword";`
5. Publish webhook.php receiver to your website.
6. Upload config.json and checkTrusted.py to your web server. 
   * Update path to checkTrusted.py in the webhook file
7. Put controls in place to prevent browsers from accessing the json and python files.
   * There is a quick example .htaccess entry to do that for Apache servers. 
8. Add the Webhook endpoint in the Meraki dashboard. (Network-Wide -> Alerts -> Webhooks).
9. Set the Webhook as the recipient of motion alerts. 