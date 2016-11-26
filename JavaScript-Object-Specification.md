The javascript functions we define will all be housed under the **AMPParse** namespace. We will divide our validation functions and model construction functions by prefixing them with the following:

 * Validation functions: **AMPParse.validate*()** (e.g. `AMPParse.validateBasicNumber()`)
 * Model construction functions: **AMPParse.build*()** (e.g. `AMPParse.buildBasicNumber()`)

Please see the [[skeleton code|Skeleton-Code#javascript-function-to-be-called-asynchronously]] for a template for building a function.

Functions we define should "consume" a portion of the hex string we retrieve and return an object with the "real" return value (returnValue) and the nibbles consumed during the construction of this object. For example, in the case of a function like `AMPParse.buildDataCollection()` we could simply run `AMPParse.buildSdnv()` to consume the SDNV off the front of the hex, returning the object

```javascript
{
  "returnValue": { "type": "Sdnv", "value": 3, "hexValue": "0x03" },
  "nibblesConsumed": 2               // This is useful for validation purposes and building things like BLOBs
}
```

From the returned object, you can use `returnedObject.returnValue.value` to determine the number of members of the data collection, then begin running `AMPParse.buildBlob()` repeatedly using [[AMPHexConsumer]] to consume all the blobs contained in the Data Collection.

Additionally, we're going to rely on the validator far less than we are on the model constructor in order to determine where errors occur. As a rule of thumb, **if you're calling another AMPParse builder, try to catch any errors that come from it and add on to their "nibblesConsumed" property**.

The error nibblesConsumed property
 * Will be present on every type of Error if you add a script tag referencing AMPSetup.js, located in the src/js/AMPSetup folder
 * Represents the number of "good" bits that were consumed. If an error is thrown because the end of the hex is reached, it should be assumed that all the nibbles consumed within the builder are bad and nibblesConsumed should be zero.

Here is a sample showing how to attach the nibblesConsumed property to an error:

```javascript
var remainingHex; // The AMPHexConsumer received in a parameter
var nibblesConsumed; // Assume this has been calculated so far
var sdnv;

for ( ... )
{
  try
  {
    // Assume we're building multiple SDNVs
    sdnv = AMPParse.buildSdnv(remainingHex);
    nibblesConsumed += sdnv.nibblesConsumed;

    someSdnvContainer.push(sdnv);
  }
  catch (err)
  {
    err.nibblesConsumed += nibblesConsumed; // This will always work as long as you import AMPSetup.js
    throw err;
  }
}
```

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

The actual value is stored as an instance of [a Long object](https://www.npmjs.com/package/long) to deal with the limitations of the default integer parsing abilities of JavaScript.

```javascript
{
  "type": "Basic Number",  // "basicNumber" is used here because this object covers int/uint/vast/uvast
  "value": (Long),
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

##Object Identifier

Object identifiers are encoded according to the ASN.1 Basic Encoding Rules, which state that a full object identifier shall be encoded by combining the first two digits of the OID tree by the equation **first octet = 40 \* first number + second number**, where all the following octets are the succeeding numbers in the tree are encoded as SDNVs.

The object identifier contains the octets as a string, and a nickname if this is a compressed OID. The **extra info** property lists the canonical name of the object identifier given by an entry in the ADM JSON file. Keep in mind that if the enclosing Managed Identifier has an issuer or tag that it may not be part of the ADM. The builder should account for this. _The ADM data JSON file is not fully defined yet._

**Full OID**
```javascript
{
  "type": "Object Identifier",
  "value": "1.3.6.1.2.3.3.1.0", // Num reports according to the agent ADM
  "extraInfo": "numReports"     // This is a string containing additional information about the OID. Typically this is just the name of the item defined in the ADM.
}
```

When a compressed OID is given, it retrieves data from a JSON file containing ADM data and determines the default ADM root for nicknames so it can fill the **extra info** property properly. 

**Compressed OID**
```javascript
{
  "type": "Object Identifier",
  "value": "0",
  "nickname": "[1]",            // Also num reports
  "extraInfo": "numReports"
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


##Managed Identifier Collection

As per the title, this object contains multiple Managed Identifiers. Managed identifier collections are also used as Report Templates.

```javascript
{
  "type": "Managed Identifier Collection",
  "value": [
    { "type": "Managed Identifier", ... },
    { "type": "Managed Identifier", ... },
    ...
  ]
}
```

#Higher Level Data Types

These data types are like the basic data types but are higher order and more part of AMP structure.

##MID (Managed Identifier)

The MID type contains data about its header and the contained object within its OID. Externally defined data and Controls are represented by an MID.

```javascript
{
  "type": "Managed Identifier",
  "header": {
    "isCompressed": true, // The OID type has 2 bits - 1 for whether or not it's compressed and 1 for if it's parametrized
    "isParametrized": true,
    "hasTag": true,
    "hasIssuer": true,
    "enclosedStructId": "Control"  
    // The above will be an item from the AMP Structure list
  },
  "issuer": {"type": "Sdnv", ...},
  "value": { "type": "Object Identifier", ... },
  "parameters": { "type": "Data Collection", ...}, // The typed data collection containing the parameters
  "tag": {"type": "Sdnv", ...}
}
```

##Expression

An expression consists of a return type and an MID collection with the literals and operations necessary to compute the expression. Predicates are represented by expressions and just return a boolean value.

```javascript
{
  "type": "Expression",
  "returnType": "Vast", // We'll have some table somewhere that lists the data types associated with their enumerations
  "value": { "type": "Managed Identifier Collection", ... }
}
```

##Variable

A variable has an ID, a type, and an expression which represents how it's initialized.

```javascript
{
  "type": "Variable",       // The type, as per the standard
  "identifier": { type: "Managed Identifier", ... } // Unique identifier for this variable
  "variableType": "Real32", // The actual type of this variable
  "value": { "type": "Expression", ... }
}
```

##Report Entry

A report entry is just an MID followed by a typed data collection.

```javascript
{
  "type": "Report Entry",
  "identifier": { "type": "Managed Identifier", ... },
  "value": { "type": "Data Collection", "isTyped": true, ... }
}
```

##State-Based Rule

A state based rule has an identifier, a start time (timestamp), a condition (expression), a number of times to execute (a unsigned integer), and an action constructed by an MID collection. The action is the "value" in this case, as the rest is just metadata about the action.

```javascript
{
  "type": "State Based Rule",
  "identifier": { "type": "Managed Identifier", ...},
  "startTime": { "type": "Timestamp", ... },
  "condition": { "type": "Expression", ... },
  "count": { "type": "Basic Number", "precision": "Integer", "isSigned": false, ... },
  "value": { "type": "Managed Identifier Colleciton", ...}
}
```

##Time-Based Rule

A time based rule has an identifier, start time, period (number of seconds between executions), count (number of times to execute), and an action to take. Like the [[State-Based Rule|JavaScript-Object-Specification#state-based-rule]], what's really important is the action itself while all other information is metadata about the action. Thus the action is still the value.

```javascript
{
  "type": "Time Based Rule",
  "identifier": { "type": "Managed Identifier", ... },
  "startTime": { "type": "Timestamp", ... },
  "period": { "type": "Basic Number", "precision": "Integer", "isSigned": false, ... },
  "count": { "type": "Basic Number", "precision": "Integer", "isSigned": false, ... },
  "value": { "type": "Managed Identifier Collection", ... }
}
```

##Macro

A macro is just an MID followed by an MID Collection. The MID identifies the Macro and the MID collection contains all the controls to execute when the macro is called.

```javascript
{
  "type": "Macro",
  "identifier": { "type": "Managed Identifier", ... },
  "value": { "type": "Managed Identifier Collection", ... }
}
```

#AMP Message Components

These are the top-level structures from which all other data types are built.

##AMP Message

Depending on the opcode, the AMP message could have various kinds of contents. Here is the basic structure:

```javascript
{
  "type": "AMP Message",
  "header": {
    "hasTrailer": true // This is the "ACL used" field
    "negativeAcknowledgement": true,
    "acknowledgement": true,
    "opcodeValue": 0,
    "opcodeName": "Register Agent"
  },
  "value": 
    // For register agent
    {
      "agentId": { "type": "Blob", ... }
    }

    // For Data Report
    {
      "time": { "type": "Timestamp", ... },
      "receiverName": { "type": "Blob" },
      "entries": [ 
        { "type": "Report Entry", ... },
        { "type": "Report Entry", ... }
      ]
    }

    // For Perform Control
    {
      "startTime": { "type": "Timestamp", ... },
      "controls": { "type": "MID Collection", ...}
    }
}
```

##Message group

The message group is just a collection of messages

```javascript
{
  "type": "Message Group",
  "timestamp": { "type": "Timestamp", ... },
  "value": [
    { "type": "Message", ... },
    { "type": "Message", ... }
  ]
}
```