## Deployment Changes
    cd /srv/doormon
    sudo apt-get install python3-venv
    sudo -u doormon python3 -m venv venv
    venv/bin/pip install irc
    sudo gpasswd -a doormon audio

## Service Changes
change the ExecStart line in doormon.service to be `ExecStart=/srv/doormon/venv/bin/python /srv/doormon/doormon.py`



