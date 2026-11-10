In order for this method to work, you will need CommandRunner, awk & xgamma installed on your Linux system.

In Linux Mint, CommandRunner is built in and only needs activation - [see this reply posting by laederlappen](https://forums.linuxmint.com/viewtopic.php?t=245875). For other distributions of Linux, there is a Rust version available.

1) create a text file in **~/bin** and call it something like _show-gamma_.

2) add the following line in the new text file:
**/usr/bin/xgamma 2>&1 | awk '{print "-" $2 "-" $3}'** _<<< substitute a space for the '-' signs_

3) save the file and set the executable bit with _chmod +x [filename (like show-gamma)]_

4) open the Configure menu of CommandRunner and tell the applet where your script is.