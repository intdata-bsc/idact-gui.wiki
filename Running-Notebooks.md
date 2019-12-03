[[images/show_jobs_in_the_queue.png]]

** Description

Shows allocated nodes and local ports for Jupyter Notebooks (if were deployed) on the selected cluster. Also allows to cancel jobs, open deployed notebook in the browser and deploy a notebook on the allocated node

** Fields purpose

| Name |  Description |
|------+--------------|
| Cluster name | Name of the cluster of witch nodes and Jupyter Notebooks should be shown. It is automatically populated with clusters that are in the =.idact.config= file. | 

*** Nodes tree

| Column name | Description |
|-------------+-------------|
| Name | Cluster name on the top level, job ID for nodes collection. |
| Host | Hostname of the node. |
| Port | Port on the node. |
| Cores | Core count on the node. |
| Memory | Memory allocated on the node. |
| Allocated until | Time when the job ends (end time of nodes allocation). |
| Jupyter Notebook port | Local port for Jupyter Notebook. |


** Idact console code

*** idact.allocate_resources
idact.allocate_resources allocates nodes. To show help, type:
#+BEGIN_EXAMPLE
python -m idact.allocate_resources --help
#+END_EXAMPLE 

Here is an example of idact.allocate_resources command:
#+BEGIN_EXAMPLE
python -m idact.allocate_resources cluster_name
#+END_EXAMPLE 

Available arguments table:

| Name | Type | Default | Required | Description |
|------+------+---------+----------+-------------|
| cluster_name | str |  | + | Name of the cluster on which resources should be allocated. | 
| \-\-environment, -e | str | None | | Environment path. Default: ~/.idact.conf or the value of IDACT_CONFIG_PATH. |
| \-\-save-defaults | Flag | False | | Save allocation parameters as defaults for next time. |
| \-\-reset-defaults | Flag | False | | Reset unspecified allocation parameters to defaults. |
| \-\-nodes | int | 1 | | =Allocation parameter= Cluster node count. Jupyter notebook will be deployed on the first node. |
| \-\-cores | int | 1 | | =Allocation parameter= CPU core count per node. |
| \-\-memory-per-node | str | 1GiB | | =Allocation parameter= Memory per node. |
| \-\-walltime | str | 0:10:00 | | =Allocation parameter= Maximum time to allocate the resources for. Format: =[days-]hours:minutes:seconds.= |
| \-\-native-arg | str | No native arguments | | =Allocation parameter=  Native arguments for the workload manager. Flags have value=None, e.g. =--native-arg --flag None=. Can be repeated for multiple native args: =--native-arg -arg1 v1 --native-arg -arg2 v2 (...)=. Values are not validated. Supported arguments take precedence over native arguments. Arguments specified later override earlier arguments. |

*** idact.deploy_notebook
idact.deploy_notebook deploys notebook on one of the nodes related to a given job ID. To show help, type:
#+BEGIN_EXAMPLE
python -m idact.deploy_notebook --help
#+END_EXAMPLE 

Here is an example of idact.deploy_notebook command:
#+BEGIN_EXAMPLE
python -m idact.deploy_notebook cluster_name job_id
#+END_EXAMPLE 

Available arguments table:

| Name | Type | Default | Required | Description |
|------+------+---------+----------+-------------|
| cluster_name | str |  | + | Name of the cluster on which a notebook should be deployed. | 
| job_id | str |  | + | Job ID that is related to nodes on which a notebook should be deployed. | 

