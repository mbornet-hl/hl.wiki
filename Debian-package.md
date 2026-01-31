I have created a Debian package for an easier installation.
The first version of this package is 1.176-2.
To install it, on Debian and on Debian based distributions, you can type the following commands : 
<pre>
# cd /tmp
# wget https://github.com/mbornet-hl/hl/raw/master/packages/deb/1.176-2/hl_1.176-2_amd64.deb
# dpkg -i hl_1.176-2_amd64.deb
</pre>
The binary and the scripts are installed in /usr/bin.
The configuration files are located in /usr/share/hm/config.
The wrappers for commands are located in /usr/share/hl/hl_bin.
The man mages are located in /usr/share/man/man[15].