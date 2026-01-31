I have created a Debian package for an easier installation.
The first version of this package is 1.176-2.
To install it, on Debian and on Debian based distributions, you can type the following commands : 
<pre>
# cd /tmp
# wget https://github.com/mbornet-hl/hl/raw/master/packages/deb/1.176-2/hl_1.176-2_amd64.deb
# dpkg -i hl_1.176-2_amd64.deb
</pre>
To verify that the package has been instaleld, type : 
<pre># dpkg -l hl
</pre>
and you should see something like : 
<pre>
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
|/ Err?=(none)/Reinst-required (Status,Err: uppercase=bad)
||/ Name           Version      Architecture Description
+++-==============-============-============-========================================================
ii  hl             1.176-2      amd64        Highlight (colorize) text data using regular expressions
</pre>
- The binary and the scripts are installed in /usr/bin.
- The configuration files are located in /usr/share/hm/config.
- The wrappers for commands are located in /usr/share/hl/hl_bin.
- The man mages are located in /usr/share/man/man[15].