Edit the following file with your favourite text editor<br>
`/etc/default/grub`
`i.e.`
`sudo leafpad /etc/default/grub`<br>
find the line:<br>
`#GRUB_THEME="/path/to/gfxtheme"`
<br>
press enter<br>
copy & paste the following:<br>
`GRUB_THEME="/boot/grub/themes/matrix/theme.txt"`<br>
save and exit<br>
run the command:<br>
`sudo up-grub`<br>
restart and enjoy the Matrix !!