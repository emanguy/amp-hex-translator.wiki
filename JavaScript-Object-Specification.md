#Basic Data Types

Generally, the basic data types have the same basic members:

```javascript
{
  "type": "dataType", // Types are always camel-case
  "value": 55         // The type can vary based on the data type this object encloses. It should be able to be manipulated if necessary.
  // Other data type properties go here. These are properties that cannot be gleaned by
  // using JavaScript functions/properties like Array.length
}
```
##Integers, vasts (signed, unsigned)

Basic numbers like Integers and Vasts are stored with "basicNumber" type. Additional attributes display precision and alternate display modes.

```javascript
{
  "type": "basicNumber",
  "value": 55,
  "precision": "integer", // or "vast". Name allows for expansion to 128-bit, etc. if need be
  "isSigned": true        // True/false based on whether it's signed or unsigned
  "binaryValue": "...",
  "hexValue": "..."
}
```

##Bytes

Bytes contain their base value as well as the binary representation.

```javascript
{
  "type": "byte",
  "value": 23,
  "binaryValue": "..."
}
```