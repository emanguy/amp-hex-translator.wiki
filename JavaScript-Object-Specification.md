The javascript functions we define will all be housed under the **AMPParse** namespace. We will divide our validation functions and model construction functions by prefixing them with the following:

 * Validation functions: **AMPParse.validate*()** (e.g. `AMPParse.validateBasicNumber()`)
 * Model construction functions: **AMPParse.build*()** (e.g. `AMPParse.buildBasicNumber()`)

Please see the [[skeleton code|Skeleton-Code#javascript-function-to-be-called-asynchronously]] for a template for building a function.

Functions we define should "consume" a portion of the hex string we retrieve and return an object with the "real" return value (returnValue) as well as the trailing hexadecimal (trailingHex). For example, in the case of a function like `AMPParse.buildDataCollection()` we could simply run `AMPParse.buildSdnv()` to consume the SDNV off the front of the hex, returning the object

```javascript
{
  "returnValue": { "type": "Sdnv", "value": 3, "hexValue": "0x03" },
  "trailingHex": "AFCA1291D281...",  // This is just some BS hex I made up, it shouldn't represent anything
  "nibblesConsumed": 2               // This is useful for validation purposes and building things like BLOBs
}
```

From the returned object, you can use `returnedObject.returnValue.value` to determine the number of members of the data collection, then begin running `AMPParse.buildBlob()` repeatedly on `returnedObject.trailingHex` to consume all the blobs contained in the Data Collection.

#Basic Data Types

Generally, the basic data types have the same basic members:

```javascript
{
  "type": "Data Type", // Types are always capitalized and spaced
  "value": 55         // The type can vary based on the data type this object encloses. It should be able to be manipulated if necessary.
  // Other data type properties go here. These are properties that cannot be gleaned by
  // using JavaScript functions/properties like Array.length
}
```
##Integers, vasts (signed, unsigned)

Basic numbers like Integers and Vasts are stored with "basicNumber" type. Additional attributes display precision and alternate display modes.

```javascript
{
  "type": "Basic Number",  // "basicNumber" is used here because this object covers int/uint/vast/uvast
  "value": 55,
  "precision": "Integer", // or "Vast". Name allows for expansion to 128-bit, etc. if need be
  "isSigned": true        // True/false based on whether it's signed or unsigned
  "binaryValue": "0b00000000000000000000000000110111",
  "hexValue": "0x00000037"
}
```

##Bytes

Bytes contain their base value as well as the binary representation.

```javascript
{
  "type": "Byte",
  "value": 23,
  "binaryValue": "0b00010111"
}
```

##Real32 and Real64 (Floating Point)

Floating point numbers contain their base value and a few values which describe fractional and mantissa parts of the value. The "precision" attribute makes another appearance here.

```javascript
{
  "type": "Real",
  "value": 49328282727834,
  "precision": "32"       // Or 64. Is a string to keep consistency with the previous "precision" attribute definition
  "fraction": 1.4019941,  // The real value of the fractional portion
  "exponent": 45          // Represents 2^45, as per IEEE standard
}
```

##SDNV

SDNVs contain their actual value along with the raw hex representation.

```javascript
{
  "type": "Sdnv",
  "value": 65534,
  "hexValue": "0x83FF7D"
}
```

##String

Strings only contain their value.

```javascript
{
  "type": "String",
  "value": "Some string we found in a transaction"
}
```

##Timestamp

Timestamps only contain their value and are represented by the standard JavaScript [Date object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date). Keep in mind that this date object defaults to the current time zone the user's browser is in and the AMP spec only uses UTC. Therefore, you can use the following code to initialize a Date object from the raw UTC seconds you get from an AMP transaction:

```javascript
var ampEpoch = new Date(0); // Initialize the date
ampEpoch.setUTCSeconds(1347148800); // Set the date to the specified number of seconds (this is 9/9/2012, the AMP epoch)

// You can get the raw UTC time string with this function
ampEpoch.toUTCString();

// Do math/comparisons with the raw millisecond value
var myDate = new Date(0);
myDate.setUTCFullYear(2013);
myDate.setUTCMonth(9);
myDate.setUTCDate(9);

if (myDate.getTime() >= ampEpoch.getTime())
{
  console.log("9/9/2013 is after 9/9/2012");
}
```

Contents of a timestamp:

```javascript
{
  "type": "Timestamp",
  "value": (Date),
  "isRelative": true   // True if the date above is relative
}
```

#Container Types

Container types also include the **type** and **value** properties. The value properties of these types contain arrays of contained data rather than a single value.

##Blob

Blobs hold a collection of bytes.

```javascript
{
  "type": "Blob",
  "value": [ {"type": "Byte", "value": 32, "binaryValue": "0b00010000"}, {"type": "Byte", ...}, ... ]
}
```

##Data collection (also typed)

Data collections and typed data collections are similar to blobs, but their **value** array contains objects which represent basic data types. They also contain a boolean flag which marks the (T)DC as typed or non-typed. 

*The data model for the typed DC seen in the example below can be achieved by simply consuming every SDNV on the beginning of the DC's enclosed blobs and just using the data type consumer instead of the blob consumer*

```javascript
{
  "type": "Data Collection"
  "value": [
    // Contents of "value" for a normal DC
    {"type": "Blob", "value": [ 
        { "type": "Byte", ...}, 
        {"type": "Byte", ...} 
      ]
     }

    // Contents of "value" for a typed DC
    { "type": "String", ...},
    { "type": "Basic Number", ...}
  ],
  "isTyped": true
}
```

##Table

The table container's value is a 2-dimensional array containing the content of each row of the table. The table container also has an attribute which has the names of every column. You may need to parse the DCs here manually because they enclose specific types (unlike the TDC, which expects a type list BLOB). The format of a table is listed below.

```javascript
{
  "type": "Table",
  "columnNames": [ 
    {"type": "String", "value": "Column 1 title"},   
    {"type": "String", "value": "Column 2 title"}
  ]  
  "value": [  // These are the rows of the table. You'll have to manually parse these as well.
    [ 
      {"type": "Timestamp", "value": (Date), "isRelative": false},
      ...
    ],
    ...
  ]
}
```

##MID (Managed Identifier) \[\[UNDER CONSTRUCTION\]\]

The MID type contains data about its header and the contained object within its OID. Because the OID is just another Blob enclosing a type, just consume its SDNV again and use the type consumer necessary for this object.

```javascript
{
  "type": "Managed Identifier",
  "header": {
    "isCompressed": true, // The OID type has 2 bits - 1 for whether or not it's compressed and 1 for if it's parametrized
    "isParametrized": true,
    "hasTag": true,
    "hasIssuer": true,
    "enclosedTypeId": 3  // 3 means it's a control
  },

  value: ...
```

  

