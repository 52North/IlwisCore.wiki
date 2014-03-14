## Setup How-To
* Download version 3.0a2 here [http://nsis.sourceforge.net/Download](http://nsis.sourceforge.net/Download)
* Since we encountered problems about max_str_length == 1024 and PATH Environment:
[http://nsis.sourceforge.net/Environmental_Variables:_append,_prepend,_and_remove_entries](http://nsis.sourceforge.net/Environmental_Variables:_append,_prepend,_and_remove_entries)
* also download the special build here:
[http://nsis.sourceforge.net/Special_Builds](http://nsis.sourceforge.net/Special_Builds)
The special build is only a zip file containing makensis.exe and some extra files, so simply extract them and overwrtie the installed files. the special build is now able to manipulate strings of length 8192.
PLEASE make shure you test strings read from registry like 'StrCmp $str ""' and prevent writing strings to registry which could exceed this maximum lenght.