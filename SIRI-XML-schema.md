# SIRI XML Document Structure 

Siri XML document have a root <Siri> element that indicates the schema and version to which the document conforms.

```xml
<Siri xmlns="......" xmlns:xsi="......" version="..." xsi:schemaLocation="....">
```

## Structure of the xxxDelivery element
The **`xxxDelivery`** element consists of two sections:

### 1. Header

The header contains a mandatory `ResponseTimestamp` element

### 2. Payload
**corresponds to the description of the object itself independently of any and other headers**


# SIRI Schema Overview 

The SIRI XML schema is encoded as a W3C .xsd schema, and is modularized into a number of reusable sub schemas and type packages.  The schema and has been validated against mainstream validators and there are working applications using common tools.

# Namespaces

To overcome earlier  tool limitations, the original 1.0 SIRI schema used a single  chameleon namespace for all include packages .

Subsequent version of the schema (1.2a, 1.3..) use an explicit  namespace for each siri package and respect the namespaces of other packages eg ifopt." . 

Users are recommended to use a  version of SIRI with the explicit namespaces as this now works better with tools.