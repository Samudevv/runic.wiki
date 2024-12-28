# Runic Wiki

Welcome to the runic wiki! I hope you will enjoy your time here :-).

## Table of Contents

1. [Rune Configuration Documentation](Rune)<br>
   Configuration file which controls everything that runic does.
2. [Runestone Documentation](Runestone)<br>
   Intermediate Language file that stores information about the contents of a library.
3. [Extern System](#extern-system)<br>
   Refer to types that come from other libraries.
4. [Wrapper](#wrapper)<br>
   Create a wrapper for code that is either not exported into the library or not compatible with the C-ABI.
5. [How system include files are handled](#how-system-include-files-are-handled)<br>
   runic tries to be as host independent as possible. This of course also includes ignoring system headers (e.g.: `/usr/include/`) and such from the host system.
6. [Overwrite System](#overwrite)<br>
   Manually overwrite certain types or symbols (or aspects of them) in case runic just won't generate it as you like it.
