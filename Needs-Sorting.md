# Important AndroidManifest.xml Items

## <uses-permission />

- Requests a permission that the application must be granted in order for it to operate. 
- Before API 23 all permissions are granted at install time 
- After API 23 the user must approve permission requests at execution

`<uses-permission android:name="string" />`



## <permission>

Declares a permission that can be used to limit access to specific components 

<permission android:name="string" />

Permission groups can be declared with the <permission-group> element.

The android:protectionLevel can be one of :

| Value             | Description                                                  |
| ----------------- | ------------------------------------------------------------ |
| Normal            | Default. Low risk permission giving requesting applications access to isolated application-level features with minimal risk to other apps or users. |
| Dangerous         | Would give access to private user data or control over the device that can negatively impact the user |
| Signature         | Permission granted only if the requesting application is signed with the same cert as the application declaring the permission |
| SignatureOrSystem | Grants only to applications that are in the system image or signed with the same cert as the application declaring the permission |

## <uses-sdk>

The important thing to look for is `minSDKVersion` - designated the minimum API level needed to run the app.

## <application>

The important tags to look at are:

android:debuggable - Is the application debuggable?

android:permission - Permissions the applies to all of the application components. It is overwritten by the permission attributes of individual components. 

NEEDS COMPLETING