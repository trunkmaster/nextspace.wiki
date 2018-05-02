In general to join development you need:

1. CentOS 7 (virtual machine is OK)
2. Install packages listed here https://github.com/trunkmaster/nextspace/releases
3. Fetch sources from github
4. Install devel packages (Build-Requires) listed in 'nextspace-frameworks.spec' inside Frameworks subdir
5. Build frameworks (make; make install)
6. Install devel packages (Build-Requires) listed in 'nextspace-desktop.spec' inside Applications subdir
7. Build applications (make; make install)
8. Start login panel application with 'systemctl start loginwindow'
9. Done!
