# how to .deb it

1 . first of all, you must clone it to local folder in your computer by type this:

`git clone https://github.com/avi-software/hebrew-cal.git`

2 . run this command to deb it:

`git buildpackage  -uc -us`

that should make you a debian package.
if you get errors let me know.

3 .to check Internal errors type this:

`lintian -IE --pedantic ../hebrew-cal_1.0-1_amd64.changes`

for me it was clear from errors, please tell me if it is not.


***