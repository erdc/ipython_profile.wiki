Prerequisites: ipython stacks on cluster and client machines

# Configure a working profile on the login node

```bash
ipython profile create --profile=test --parallel
```
Edit `.ipython/profile_test/ipcluster_config.py` so that engines are properly started, for example:

```Python
c.IPClusterStart.log_level = 'DEBUG'
c.IPClusterEngines.engine_launcher_class = 'PBS'
c.PBSEngineSetLauncher.batch_template = ur"""#!/bin/bash
#PBS ...
aprun -n {n} ipengine --profile-dir={profile-dir}
"""
```
Edit `.ipython/profile_test/ipcontroller_config.py` so that engines on the backend (compute nodes) can register, for example:

```Python
c.HubFactory.ip = u'*'
```
**Getting the right ip can be tricky as frontend nodes can have many interfaces, running these [scripts](https://github.com/minrk/ping-zmq) on frontend (controller.py) and backend (engine.py) can help find the working interfaces**

Test the config

```bash
ipcluster start -n 32 --profile=test
ipython --profile=test
```
```Python
from IPython.parallel import Client
c = Client()
c.ids
c[:].apply_sync(lambda : 5)
```
# Edit `mycluster_frontend/ipcontroller_config.py` with correct  ssh server name:

```bash
cd ~/.ipython/
cp -r profile_test
cp -r mycluster_frontend
```

```Python
c.IPControllerApp.ssh_server = u'mycluster.edu'
```
# Configure a working profile on your remote client that uses SSH (cluster) and SSHProxy (engines)

```bash
ipython profile create --profile=test --parallel
```
Edit `ipcluster_config.py` 

```Python
c.IPClusterStart.controller_launcher_class = 'SSH'
c.IPClusterEngines.engine_launcher_class = 'SSHProxy'
c.SSHLauncher.ssh_cmd = ['/usr/local/ossh/bin/ssh']
c.SSHLauncher.scp_cmd = ['/usr/local/ossh/bin/scp']
c.SSHClusterLauncher.remote_profile_dir = '.ipython/profile_mycluster_frontend
c.SSHProxyEngineSetLauncher.hostname = 'mycluster.edu'
```
```bash
ipcluster start -n 32 --profile=test
```
# Clone this  repository and create branches for `id/mycluster`  and `id/mycluster_frontend` if you like.