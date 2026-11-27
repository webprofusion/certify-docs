---
id: scripting
title: DNS Scripting
description: Update DNS for certificate validation with your own script, on Windows or Linux.
---

To provide your own script to update DNS you need to create (or source) a script which expects the following sequence of arguments and updates a corresponding TXT record in your DNS zone. On Windows this is a Windows (CMD) batch file. On Linux it is an executable script, such as a shell script.

- Target Domain (e.g. `example.com`)
- Record Name (e.g. `_acme-challenge.example.com`)
- Record Value (e.g. `ABCBD123456789`)
- Zone Id (e.g. `OptionalZoneId`, this is often useful to match the specific zone to update). If you have not set a Zone Id, this argument is left out and your script gets three arguments.

## Windows

Given a script at _C:\customscripts\UpdateDNS.bat_, this will be executed as:

```
C:\customscripts\UpdateDNS.bat example.com _acme-challenge.example.com ABCBD123456789 OptionalZoneId
```

## Linux

Given a script at _/opt/customscripts/update-dns.sh_, this will be executed as:

```
/opt/customscripts/update-dns.sh example.com _acme-challenge.example.com ABCBD123456789 OptionalZoneId
```

The script is started directly, not through a shell, so it must:

- Start with a shebang line such as `#!/bin/sh` or `#!/bin/bash`.
- Be executable by the user the service runs as (e.g. `chmod +x /opt/customscripts/update-dns.sh`).
- Use Unix (LF) line endings. A script saved with Windows (CRLF) line endings will not start.

A minimal example:

```sh
#!/bin/sh
# Called with the parameters <target domain> <record name> <record value> <zone id (optionally)>

domain="$1"
record_name="$2"
record_value="$3"
zone_id="$4"

# TODO: call your DNS provider's API (e.g. with curl) to add the TXT record

echo "Creating TXT record $record_name with value $record_value"
```

To check the script works for the service user, run it as that user, e.g. for the standard install which runs as user `certify`:

```
sudo -u certify /opt/customscripts/update-dns.sh example.com _acme-challenge.example.com TestValue
```

If the service runs in a container, the script must be available inside the container (e.g. on a mounted volume), along with any programs it calls.

## Important Notes

- Your script will run as the background service user, not as your account. On Windows this is Local System by default. On Linux this is the user the service runs as (`certify` for the standard install).
- The script runs on the machine which performs the certificate request.
- Use the full path to your script. Environment variables in the form `%NAME%` are expanded in the path on both Windows and Linux. Shell forms such as `$HOME` and `~` are not.
- You should assume the working directory of the process will not be the same as the script.
- The app waits up to 2 minutes for your script to finish. A script still running after that is stopped, along with anything it started, and the request continues.
- If your script exits with a non-zero exit code this is logged as a warning, but the request continues. If the TXT record was not created, the request then fails at validation.
- When an 'apex domain' like `example.com` is included in the certificate request for a wildcard (e.g. `*.example.com`) both TXT records will have the same name but different values, so updates need to add to the TXT record values. For this reason it's also a good idea to provide a (well tested!) delete script to clean up the TXT record once the request has completed, otherwise your TXT record values will grow with every validation attempt.

## Calling a Python or node script

### Windows

To use a Python script (or similarly Node etc) start with a .bat file which can then forward all the arguments as required to your script using `%*` (or you could pass specific arguments if you needed). Note also the fully qualified path to the python exe (or node) as your script will run as local system (using the apps background service) and the path environment variable settings may be different:

```bat
REM This script would be called with the parameters <target domain> <record name> <record value> <zone id (optionally)>

REM this example then calls a custom python script forwarding all the arguments

c:\python27\python.exe create_dns_txt_example.py %*
```

### Linux

No wrapper script is needed. Make your Python (or Node etc) script executable and start it with a shebang line for its interpreter, then use the path to that script directly:

```python
#!/usr/bin/env python3
```

The interpreter must be installed and on the path of the user the service runs as. If it is not found, use its full path in the shebang line instead (e.g. `#!/usr/bin/python3`).

### Example Python script

In the following Python example the args are available in the `sys.argv` list. This example passes that list to a function called `main` and logs some example stuff (`create_dns_txt_example.py` logging to `dns_create_test.log`).

Your real script would use your DNS providers API or a library such as Apache libcloud.

```python
# Example

import sys
import os
import getopt
import logging

# TODO: added module for DNS updates (libcloud etc)


def main(argv):

    # init logging etc
    logging.basicConfig(filename='dns_create_test.log',
                        filemode='a', level=logging.INFO)

    logging.info("Example Python DNS helper.")

   # TODO: setup your DNS provider (apache libcloud etc)

   # TODO: add/append the txt record

    logging.info("args: " + " ".join(sys.argv))

    logging.info(
        "If this script did anything it would create a TXT record called " + sys.argv[2]
        + " with the value " + sys.argv[3]
        + " you could optionally use the domain ("+sys.argv[1]+") "
        + " or zoneId ("+sys.argv[4]+") in your python script")


#########################################
if __name__ == "__main__":
    main(sys.argv)

```

On Windows, when the script runs the app will call the .bat file like:

```
ExampleDNSCreatePython.bat mydomain.com _acme-challenge.mydomain.com ABCD1234 myoptionalZoneId
```

Which in turn (based on the above example .bat) will call the python script as:

```
c:\python27\python.exe create_dns_txt_example.py mydomain.com _acme-challenge.mydomain.com ABCD1234 myoptionalZoneId
```

## Troubleshooting on Linux

If the script can't be started, the request log shows *Error Running Script* with one of the following:

- **Exec format error**: the script has no shebang line. Add one as its first line, e.g. `#!/bin/sh`.
- **Permission denied**: the script is not executable, or the user the service runs as can't access it. Use `chmod +x`, and check the permissions of the script and its parent directories.
- **No such file or directory**: the path is wrong, the script has Windows (CRLF) line endings, or the interpreter named in the shebang line is not installed.
