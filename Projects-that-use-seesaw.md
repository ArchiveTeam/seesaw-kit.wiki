If you've written something based on seesaw, feel free to add it to this list.  Please add your repository and/or Github URL, the relevant Archive Team wiki page (if any), and any interesting use of seesaw that you'd like to mention.

## ArchiveBot
https://github.com/ArchiveTeam/ArchiveBot / http://www.archiveteam.org/index.php?title=ArchiveBot

ArchiveBot's downloaders use wget-lua controlled by seesaw; using seesaw grants us the ability to spin up/spin down download workers (capacity permitting).  The pipeline is (probably) notable for a large number of custom tasks.

## patch-grab
https://github.com/ArchiveTeam/patch-grab / http://archiveteam.org/index.php?title=Patch.com

The patch.com grabber is a pretty standard seesaw pipeline; however, it does demonstrate the use of tornado.HTTPClient to expand short item names into longer URL manifests.