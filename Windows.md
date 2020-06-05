> Make sure to disable DNS Client Service if you are going to use any larger pack than blu. Follow the guide [here](Configuration).

## Download Software
The following softwares will only modify your system's hosts file and few other built-in features might help getting the job done with more ease!
| SOFTWARE | HOMEPAGE | SUPPORTED OS | DOWNLAOD | LICENSE |
|:--------:|:--------:|:------------:|:--------:|:-------:|
| HostsMan | [LINK](http://www.abelhadigital.com/hostsman/) | Windows XP SP2, Vista, 7, 8, 8.1, 10, Server 2003 SP1, Server 2008, Server 2008 R2, Server 2012, Server 2012 R2 | [LINK](http://www.abelhadigital.com/hostsman/#downloads) | [Freeware](http://www.abelhadigital.com/licenses/hm-license.pdf) |
| SwitchHosts | [LINK](https://oldj.github.io/SwitchHosts/) | Windows XP SP2, Vista, 7, 8, 8.1, 10 | [LINK](https://github.com/oldj/SwitchHosts/releases) | [MIT](https://github.com/oldj/SwitchHosts/blob/master/License.md) |

_*Download any of the softwares to progress with the installation guide._

## Usage Guide

### HostsMan
#### First Setup
- Download the software and install.
- Open the software with administrator privilege.
- Now add the source of the pack -
  - Choose a protection pack or extension and copy its `HOSTS RAW` link from [Github](https://github.com/EnergizedProtection/block#formats) or [Web](https://block.energized.pro/).
  - Open the software and go to `Manage sources` > `Add  Source...`.
  - Paste the `HOSTS RAW` link you copied earlier in the `File name or URL:` box.
  - Enter the pack name in the first name box.
  - Press `OK` and close the tab.
- Now on the main software window, Click the `Check for Updates` button.
- The software will download the latest pack and place in hosts file automatically.

#### Update Hosts
- Open the software with administrator privilege.
- Click the `Check for Updates` button and after checking for update, click `Yes`.
- The software will download the latest pack and place in hosts file automatically.

#### Uninstall Hosts/Restore Backup
- Open the software with administrator privilege.
- Go to menu `Tools` > `Backup Manager...` > Select `*Original Hosts*`.
- Now click `Restore Backup`.
- It will uninstall the applied hosts pack and restore the original hosts.

---

### SwitchHosts
#### First Setup
- Download the software and install.
- Open the software with administrator privilege.
- Now add the source of the pack -
  - Choose a protection pack or extension and copy its `HOSTS RAW` link from [Github](https://github.com/EnergizedProtection/block#formats) or [Web](https://block.energized.pro/).
  - Open the software and click `+` > `Remote`.
  - Paste the `HOSTS RAW` link you copied earlier in the `URL:` box.
- Select `Auto Refresh` time `24 hours`.
- Click `OK` and enable the hosts in sidebar.

---

_**If you are facing any kind of lag, delay and freezing issue; internet disconnect or browser not working - just disable the DNS Client Service, and it will be alright. For guide, head to the [Configuration](Configuration) guide. Which you missed earlier because you didn't read the guide properly._
