## Deployment changes
    cd /srv/doormon
    sudo apt-get install python3-venv
    sudo -u doormon python4 -m venv venv
    venv/bin/pip install irc
    sudo gpasswd -a doormon audio

## service changes
change the ExecStart line in doormon.service to be /srv/doormon/venv/bin/python /srv/doormon/doormon.py



