The AMP Hex Translator provides an interface for defining the "plain english" name of OIDs not in the standard AMP Application Data Manifest. In an attached JavaScript file that uses **src/js/model/oid/oid.js** and its dependencies, you can add calls to the following functions:

# Add new "plain english" OID representations

**AMPParse.addOid(oidArr, label)** is used to add a new OID. The `oidArr` parameter is an array containing all the members of the OID tree path taken to get to a specific ADM entity. For example,

```javascript
// This would add the oid 1.3.6.1.2.3.3.10.20 titled "My Custom OID"
AMPParse.addOid( [1, 3, 6, 1, 2, 3, 3, 10, 20], "My Custom OID" );
```

# Set the default OID root for compressed OIDs

**AMPParse.setDefaultOidRoot( rootArr )** is used to change the default OID root. For example, if the OID root was "1.3.5", any nicknamed OIDs would have the "1.3.5" prepended to the nickname and data value, such as "[4].5" becoming "1.3.5.4.5". rootArr is structured the same as oidArr in the `AMPParse.addOid` function.

```javascript
// This sets the root to 1.3.5
AMPParse.setDefaultOidRoot( [ 1, 3, 5 ] );
```