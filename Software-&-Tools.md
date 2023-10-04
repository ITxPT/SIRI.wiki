# Data production & quality 📊
## Formatting of code
### Xmllint
[Xmllint](https://github.com/SIRI-CEN/SIRI/wiki/Formatting-of-Code#xmllint) is a tool that helps harmonize XML, XSD, and WSDL files before integrating them into your project. To achieve this, you can use the following shell script:

```bash
#!/bin/bash
/usr/bin/find . -name "*.xsd" -type f | while read i; do
  XMLLINT_INDENT=" " xmllint --pretty 1 "$i" > "$i.pretty"
  mv "$i.pretty" "$i"
done

/usr/bin/find . -name "*.xml" -type f | while read i; do
  XMLLINT_INDENT=" " xmllint --pretty 1 "$i" > "$i.pretty"
  mv "$i.pretty" "$i"
done

/usr/bin/find . -name "*.wsdl" -type f | while read i; do
  XMLLINT_INDENT=" " xmllint --pretty 1 "$i" > "$i.pretty"
  mv "$i.pretty" "$i"
done

echo "Finished formatting"
```
You can execute the script with `bash xmllint-check.sh`. If you're on a Windows machine, you can use it via Cygwin (see [installation instructions](https://cygwin.com/install.html)).

#### Resources

- [Xmllint Usage](http://xmlsoft.org/xmllint.html)
- [Xmllint Download](http://xmlsoft.org/downloads.html)
- [Xmllint Installation](https://stackoverflow.com/questions/19546854/installing-xmllint)
- [Install Cygwin for Bash on Windows](https://cygwin.com/install.html)

### TravisCI

The formatting with Xmllint as shown above doesn't need to be done by the contributors. Changes to the SIRI-CEN repo are automatically corrected (or reformatted respectively) by TravisCI. If contributors still want to utilize Xmllint or want to check/validate the changes themselves, they can use the `xmllint-check` script provided in the [/.travis](https://github.com/SIRI-CEN/SIRI/tree/integration/.travis) subfolder.


## Validators 

| Tool Name | Description | Profile | URL |
|-----------|-------------|---------|-----|
|BODS|Validator of TransXChange and SIRI-VM| |https://github.com/department-for-transport-BODS/bods|


# Mapping & Conversion 🛠️
## Conversion and connectors to SIRI software and between other formats

| Tool Name | Description | Profile | URL |
|-----------|-------------|---------|-----|
| aNSHAR | Java based tool to connect, validate and redistribute SIRI. (Act as a national aggreagation hub for all SIRI feeds in Norway) | Norwegian | https://github.com/entur/anshar |
| OneBusAway SIRI | A set of tools to connect to and convert SIRI. |  |https://github.com/OneBusAway/onebusaway-siri  |
| iRYS| A set of tools to connect and redistribute SIRI |  | https://github.com/afimb/irys  |

## Canonical mapping

In the framework of the CEN work for the extension, a canonical mapping was made between NeTEx Part 5 /SIRI and GBFS. It is available [here](https://data4pt.org/w/images/5/5b/Canonical_mapping_-_NeTEx_and_SIRI_new_modes_with_GBFS.pdf).