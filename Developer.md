# Developer Tips and Known Issues
***WARNING*** If you intend to edit SIREN files, please do so with reasonable experience in python, html, javascript, php, and google. Good luck, and feel free to let me know if you have questions!

## Known Issues
The telnet pivoting utility is not tested, and thus may not work as expected. Edit within ssh_server.py file under the telnet condition.  
SSH cannot pivot to initial detonation chamber. A fix has been attempted, but was not successful.  
The entire javascript/php implementation is sloppy. In order to code these, I had to learn both languages in a short time frame. I highly recommend optimizing these.  

## Opportunities for Expansion
SIREN includes two files, http_server.py and ftp_server.py. These were initial ideas that were scrapped for the 2016/17 capstone. These are a great opportunity for expansion of SIREN into an HTTP web honeynet and ftp honeynet. 
