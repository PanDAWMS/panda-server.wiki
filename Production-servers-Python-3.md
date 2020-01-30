## Puppet prerequisite

* Puppet environment: production, Roger
* state: production
* Foreman hostgroup: `vopanda/pandaserver/server_py3`


## Python VENV

System env variable: `VIRTUAL_ENV`

Location: `/opt/panda`

```
# /opt/panda/bin/python -V
Python 3.6.8
```

PanDA code under: `/opt/panda/lib/python3.6/site-packages/pandaserver`


## Installation and Upgrade

### Full installation

Bring in optional pip dependency `atlasprod` to install oracle and rucio client:

```
/opt/panda/bin/pip install --upgrade git+https://github.com/PanDAWMS/panda-server.git#egg=panda-server[atlasprod]
```

### Upgrade PanDA code only

```
/opt/panda/bin/pip install --upgrade git+https://github.com/PanDAWMS/panda-server.git
```

## Service

```
# service httpd-pandasrv start
# service httpd-pandasrv stop
```

## Steps to online new node

* Test the cron jobs manually
* Start panda server and squid
* Open the ports 25080 (http), 25085 (squid), 25443 (https) (CSOps/CERN Firewall)
* Add to squid config as new peer (CSOps)
* Add to LB of pandaserver.cern.ch (CSOps)