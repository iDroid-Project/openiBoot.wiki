**OpeniBoot Versioning**

Due to Bootlace now being able to install OpeniBoot, there will be some changes to accommodate the shortcomings of current OpeniBoot versions 0.1.2 an earlier. These versions identify their version string to apps etc by use of an NVRAM variable. This is flawed as it is one of the few parts of the iPhone system that does not get reset/erased during a restore procedure. As such this leads to false positives whereby OpeniBoot has been erased by a restore but the NVRAM flag still makes it looks like its there.

The solution: Instead of an NVRAM based system. During an install process via either the OpeniBoot 'install' command or via Bootlace a file will get written in the root partition / named 'openiboot'. This should address the issue as during both restores and upgrades the root (disk0s1) partition gets erased. We can write to the file from OpeniBoot by using the rudimentary HFS+ implementation from planetbeing.

A (wanted) side effect of this is that the old scheme for detecting OpeniBoot versioning will be removed and *all* users will be prompted to do what will appear to be a fresh install of OpeniBoot. This ensures everyone is brought up to the latest (0.1.3 at time of writing) version of OpeniBoot and should eradicate most of the old NVRAM based OpeniBoot userbase. Future upgrades will be aware of version 0.1.3+ and appear to the user as an upgrade accordingly. (Upgrade here is purely cosmetic as the upgrade procedure is the same as a fresh install).

**Other Changes**

Include ricky26's changes?

**Technical**

* Path: ```/openiboot```
* Contents: ```0.1.3``` (String terminated by EOF, format: text)