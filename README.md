# Wi-Fi-Viewer-with-Password
Wi-Fi Viewer with Password

What the script does
Retrieves all saved Wi-Fi profiles from Windows.
Extracts each profile name.
Queries Windows for details about each profile.
Looks for the stored Wi-Fi password (Key Content).
Prints a table showing:
Wi-Fi profile name
Corresponding password (if one is stored)
Waits for the user to press Enter before closing.
Line-by-line explanation
import subprocess

Imports Python's subprocess module, which allows the script to run system commands.

data = subprocess.check_output(
    ['netsh', 'wlan', 'show', 'profiles']
).decode('utf-8', errors="backslashreplace").split('\n')

Runs:

netsh wlan show profiles

This Windows command lists all saved Wi-Fi profiles.

Example output:

All User Profile     : HomeWiFi
All User Profile     : OfficeWiFi
All User Profile     : GuestWiFi

The output is:

Captured as bytes.
Decoded into text.
Split into separate lines.
profiles = [i.split(":")[1][1:-1] for i in data if "All User Profile" in i]

Extracts profile names from the command output.

For example:

All User Profile : HomeWiFi

becomes:

HomeWiFi

The resulting list might be:

['HomeWiFi', 'OfficeWiFi', 'GuestWiFi']
for i in profiles:

Loops through every saved Wi-Fi profile.

results = subprocess.check_output(
    ['netsh', 'wlan', 'show', 'profile', i, 'key=clear']
)

Runs:

netsh wlan show profile "HomeWiFi" key=clear

The key=clear option tells Windows to display the stored Wi-Fi key in plain text if available.

.decode('utf-8', errors="backslashreplace").split('\n')

Converts the command output into readable text and splits it into lines.

results = [
    b.split(":")[1][1:-1]
    for b in results
    if "Key Content" in b
]

Searches for a line like:

Key Content            : mypassword123

and extracts:

mypassword123
print("{:<30}|  {:<}".format(i, results[0]))

Prints the Wi-Fi name and password in columns.

Example:

HomeWiFi                      |  mypassword123
OfficeWiFi                    |  office2024
GuestWiFi                     |
Error handling
Missing password
except IndexError:

Occurs when no Key Content line exists.

Examples:

Open networks
Enterprise-authenticated networks
Profiles without a stored key

The script prints an empty password field.

Command failure
except subprocess.CalledProcessError:

Handles cases where netsh cannot retrieve the profile information.

It prints:

ProfileName                  |  ENCODING ERROR

Although the message says "ENCODING ERROR", the actual cause may be a command failure rather than an encoding issue.

Final line
input("")

Keeps the console window open until the user presses Enter.

This is commonly used when the script is run by double-clicking it so the output doesn't disappear immediately.

Notes
This script works only on Windows because it relies on netsh.
It generally needs access to the local machine's Wi-Fi profile information.
It only displays passwords that Windows has stored and can reveal in clear text.
On modern systems, permissions and configuration may affect whether passwords can be retrieved.
