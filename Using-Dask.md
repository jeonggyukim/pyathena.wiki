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

See [Example notebook](https://nbviewer.org/urls/tigress-web.princeton.edu/~sm69/dask_example.ipynb).

For more information, see [Dask-Jobqueue documentation](https://jobqueue.dask.org/en/latest/index.html).

# Using Dask Dashboard
[Dask dashboard](https://docs.dask.org/en/latest/dashboard.html) is extremely useful for monitoring the currently running processes.

The screenshot below shows an example Dashboard diagnostics associated with [Example notebook](https://nbviewer.org/urls/tigress-web.princeton.edu/~sm69/dask_example.ipynb). Each row represents a *thread* (32 threads in this example), executing various *tasks* (colored rectangles) from left to right. Note that all 32 threads run in parallel.  

![dashboard_example](https://github.com/user-attachments/assets/c5fc96c1-65cf-4f42-8273-64e5c5ee5bbf)

See [Example notebook](https://nbviewer.org/urls/tigress-web.princeton.edu/~sm69/dask_example.ipynb) for how to use the dask dashboard.