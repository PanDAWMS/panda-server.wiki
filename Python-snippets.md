### Setup the environment first
```
source /etc/sysconfig/panda_server
```

### Usage of OraDBProxy, when function is not defined in task buffer
```
from taskbuffer.OraDBProxy import DBProxy
from config import panda_config
        
proxyS = DBProxy()
proxyS.connect(panda_config.dbhost,panda_config.dbpasswd,panda_config.dbuser,panda_config.dbname)
print proxyS.getDdmEndpoints()
```

### Usage of the task buffer and site mapper
```
from taskbuffer.TaskBuffer import taskBuffer
from config import panda_config
from brokerage.SiteMapper import SiteMapper

# initialize the task buffer
taskBuffer.init(panda_config.dbhost, panda_config.dbpasswd, nDBConnection=1)
# generate a site mapper object and interact with it
site_mapper = SiteMapper(taskBuffer)
site_mapper.getSite('BNL_PROD_UCORE').ddm_output
```

### Load a job and the files from the DB
```
from taskbuffer.TaskBuffer import taskBuffer
from config import panda_config
from brokerage.SiteMapper import SiteMapper

# initialize the task buffer
taskBuffer.init(panda_config.dbhost, panda_config.dbpasswd, nDBConnection=1)

# get the jobs
panda_ids = [...]
jobs = taskBuffer.peekJobs(panda_ids)
```
