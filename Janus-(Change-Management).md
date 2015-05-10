Janus is a change tracking system.
All the changes in the environments have to be recorded with Janus.
Janus makes sure that the conflicting changes will not be happening at the same time. This is done via "Change/Deployment locks".

Reason: during the failure in the system, we, usually, look at the history to understand what change has happened recently in the environment. The bigger the change, the bigger the dependency matrix of the changes. The effect may be cascading.
Solution: by reducing the change to a single component at a time on the dependency graph up and down the chain of dependencies, we can reduce the troubleshooting time. If there are no dependencies between the systems-under-change, there is almost no reason to stop the concurrent change to these systems.