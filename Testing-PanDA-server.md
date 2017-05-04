### Connect to your testbed and set up the environment
```
source /etc/sysconfig/panda_server
cd /usr/lib/python2.6/site-packages/pandaserver/test
```

### Submit an Evgen job. Returns PanDA ID.
```
python testEvgen17.py <Site> <Cloud>
```

### Get the status (e.g. defined, assigned, activated, sent, running, holding...) of a job
```
python testGetJobStatus.py <PanDA_ID>
```

### Get a job (simulating the pilot) for a particular queue. 
```
python getJobs.py <panda queue>
```

### Kill a job
```
python /data/atlpan/srv/lib/python2.6/site-packages/pandaserver/test/killJob.py <PanDA ID>
```