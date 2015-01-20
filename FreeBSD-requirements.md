# Required software
* python 2.7
* pip 2.7
* sqlite3
* py27-sqlite3
* graphics/webp
* dns/py-bonjour (Optional)

# rc.d script for FreeBSD (/etc/rc.d/comicstreamer)

> \#!/bin/sh
>
> . /etc/rc.subr
>
> name=comicstreamer
>
> rcvar=\`set_rcvar\`

> command=/opt/comicstreamer

> command_interpreter=/usr/local/bin/python

> start_cmd="/usr/sbin/daemon $command"
>
> load_rc_config $name

> run_rc_command "$1"

Don't forget to add the following to rc.conf

> comicstreamer_enable="YES"