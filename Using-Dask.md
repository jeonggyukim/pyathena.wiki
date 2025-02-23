# Using cluster resources with SLURM
```python
from dask.distributed import Client
from dask_jobqueue import SLURMCluster
# Using total 96 cores (filling a single stellar nodes), with 3 threads per process.
# interface = "ib0" tells `SLURMCluster` that the network is through infiniband.
cluster = SLURMCluster(cores=96, memory='740 GiB', processes=32, interface="ib0", walltime='00:30:00')
# cluster.scale() submits a SLURM job.
# You can view the job script using cluster.job_script()
cluster.scale(1)  # Submit for a single node; increase the number to use multiple nodes.
client = Client(cluster)

# Now, your computations below are done using the requested node!
```

For more information, see https://jobqueue.dask.org/en/latest/index.html (in particular, "dynamic clusters" section).