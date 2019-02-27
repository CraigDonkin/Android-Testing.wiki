Good resource: 

https://blog.netspi.com/four-ways-bypass-android-ssl-verification-certificate-pinning/

## Adding a Custom CA to the User Certificate Store 

* Android 6.0 or lower 
* Add attacker CA to user-added CA store
* Edit application manifest and force it to target Android 6.0 

## Network Security Configuration

* Define specific trust anchors in the '/res/xml/network_security_config.xml' file of the APK 
<?xml version="1.0" encoding="utf-8"?> 
<network-security-config> 
<base-config> 
<trust-anchors> 
<certificates src="@raw/my_ca"/> 
</trust-anchors> 
</base-config> 
</network-security-config>