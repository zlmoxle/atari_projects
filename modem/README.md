# MODEM Info
All of this related to the OLDNET serial<->wifi modem I have.

I have no idea why you're looking at this if you don't have that.

Don't forget to plug it in. It has a USBc port, but only wants 5V, so you'll need to adapt that.

## AT commands
All of these are prefixed with 'AT', no space. ex: AT$SB=9600
| cmd | desc |
| --- | --- |
| $SB=n | Set the baud rate to n where n=[300,1200,2400,4800,9600,19200,38400,57600,151200] |
| $SSID=<ssid> | Set the SSID of your wifi network here |
| $PASS=<pass> | Set the password to the wifi network here |
| C1 | Connect to the wifi. Will tell you the IP once it works |
| &W | Save to NVRAM |
| DT<host:port> | Connect to a bbs host:port. Default port is 23. |
| NET0 | Disable telnet command handling |
| IP | Get current IP |
| GEThttp://site.com:80/path | HTTP GET |
| A | Answer a ring, but not sure how that works with wifi connection |
| +++ | Disconnect |
| DS[0-9] | Use Speed Dial [0-9]
| &Z[0-9]=<host:port> | Save host:port to Speed Dial number [0-9] |
| ? or HELP | Help with commands |

Default baud rate is 300. When I was using FZD (terminal), I set the new baudrate in the terminal (it says it'll do it in 5 sec), then went and set it back in the terminal
to match. I was using 19200 without a problem recently.

## Terminal programs to try
* ANSI - wouldn't let me do the AT commands myself, so couldn't easily set the wifi up. Needs investigation
* FLASH - Same as ANSI.
* FZD - Freeze Dried Terminal? I got this to work.
* NEO
* TAZ
* EMCON

## Other notes
FZD was ANSI-capable. When I logged into a couple of different BBS (0xDECAFBAD, Futureland.today), they
initially spit out UTF-8, but you can change them to ANSI in settings. That made it MUCH easier to use.
Also set to 80 columns, 25 rows if it looks like the sizing of the terminal is off.
