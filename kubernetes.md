Kubernetes (k8s) is a distributed Operating System with many reliability features.

# Suitability

### Suitable for

Most k8s ideas came from Google's internal "Borg" platform, so it mostly solves large company size problems:

* [standardised way to deploy many applications of many teams across many servers](https://github.com/guschris/problems/wiki/Manage-and-operate-hundreds-of-applications-efficiently)
* efficient usage of hardware, i.e. lightweight containers not heavyweight VMs
* [staged-rollout of application changes, e.g. web sites can be upgraded without loss of service](https://github.com/guschris/problems/wiki/Deploy-website-updates-without-downtime)
* [scaling applications to deal with high load](https://github.com/guschris/problems/wiki/Keep-website-response-time-acceptable-during-traffic-peaks) 
* automatic monitoring and restarting of failed services, deals with both hardware and software failures

### Unsuitable for

* Small numbers of services
* Small number of servers
* Inexperienced team
* requires dedicated staff or and managed service, e.g. cloud provider

# Features

The biggest feature is dealing with **transient failure**, which comes in many forms, for example:
* new [pods](https://kubernetes.io/docs/concepts/workloads/pods/) will be created on a different [nodes](https://kubernetes.io/docs/concepts/architecture/nodes/) when hardware fails
* [workloads](https://kubernetes.io/docs/concepts/workloads/) will be restarted if they stop responding
* batch [jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) will be retried on failure

Additional features include:

* common [logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/) to files, or via agents
* security, including permissions of who can do what
* managing environment variables, command line args, and config files via [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
* storing passwords or private keys via [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
* DNS management via Services, i.e. one DNS entry for multiple backend pods
* [namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) are like schemas in a database, e.g. namespaces for environments (dev, test, prod)
* extensions, see https://operatorhub.io/
* applications are internal to the cluster and are only exposed via [services](https://kubernetes.io/docs/concepts/services-networking/service/) 
 and [ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)


# OS terms in k8s

| OS | k8s |
|----|-----|
| You run a program on a "server" | You run a [workload](https://kubernetes.io/docs/concepts/workloads/) of container(s) on a [cluster](https://kubernetes.io/docs/concepts/architecture/) |
| A running program is a "process" | A [workload](https://kubernetes.io/docs/concepts/workloads/) runs [pods](https://kubernetes.io/docs/concepts/workloads/pods/) on one or more [nodes](https://kubernetes.io/docs/concepts/architecture/nodes/) of a [cluster](https://kubernetes.io/docs/concepts/architecture/) |
| Background programs, typically started on boot, known as "daemons" | Background programs are [DaemonSets](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) and run on all (or matching) nodes |
| You can schedule programs using "cron" | You schedule jobs using [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) |
| You the OS "kernel" controls the processes running on the server | The [control plane](https://kubernetes.io/docs/concepts/architecture/) controls the workloads running on the nodes of the cluster |

# Workload types

* [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) is used for managing stateless workloads, e.g. a webserver that queries a database.
* [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) is used for workloads that need to manage files on a [volume](https://kubernetes.io/docs/concepts/storage/volumes/), e.g. a database.
* [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) are batch jobs that run once ([CronJobs](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) run repeatedly)

There is an additional type, [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/), but you usually define a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) an let that manage ReplicaSets for you.

# Creating, changing and deleting Workloads

The [kubectl](https://kubectl.docs.kubernetes.io/references/kubectl/) program can be used in 3 ways:

| kubectl usage | Learning curve | Typically used  for|
|---------------|----------------|-----------------|
| imperative commands | lowest   | development     |
| single YAML files | medium     | production      |
| directories of YAML files | highest | production |

Configuration is stored in YAML files, and as we typically want different configuration in different environments I would recommend [Kustomize](https://github.com/kubernetes-sigs/kustomize), as the alternative, templated YAML, is hideous.

Configuration has an element of **non-determinism** to it, you ask the [control plane](https://kubernetes.io/docs/concepts/architecture/) to deploy, then it creates pods at some point in the "near future".

# K8s, VMs, containers, what?

What is the difference between VMs, containers and k8s?

| Thing | Description | Security | Cost/Benefit |
|-------|-------------|----------|--------------|
| Virtual Machine (VM) | Turns one physical server into multiple virtual servers | Hardware (best) | Uses more memory per VM, good security, 1s per server? |
| Docker               | Run multiple containers as separate processes on one server | [Namespace](https://en.wikipedia.org/wiki/Linux_namespaces) | Uses less memory per container, okay security, 10s per server? |
| k8s                  | Run containers as separate processes on **a cluster of servers** | [Namespace](https://en.wikipedia.org/wiki/Linux_namespaces) (see below) | Uses less memory per container, okay security, 100s per cluster? | 

**Note:** k8s security can be enhanced to VM level by configuring nodes to use [Firecracker](https://firecracker-microvm.github.io/).

# Costs

Although k8s is free and open source there is a cost of using it, sometimes called the "Kubernetes Tax", which is the cost of **learning, operating and maintaining** k8s.  

k8s is [regularly updated](https://kubernetes.io/releases/), who is going to upgrade your cluster?


# Tools worth remembering

* [Knative](https://knative.dev/docs/concepts/) is a "serverless" platform which Google markets as [Cloud Run](https://cloud.google.com/run).
* [Skaffold](https://skaffold.dev/) is a Google tool for automatically building and deploying (CI/CD), and has [IDE integration](https://skaffold.dev/docs/install/#managed-ide) for [VSCode](https://marketplace.visualstudio.com/items?itemName=GoogleCloudTools.cloudcode) and JetBrains IDEs.
* [Argo Workflows](https://argo-workflows.readthedocs.io/en/latest/) is a workflow orchestration tools for multi-step jobs.
* [Argo CD](https://argo-cd.readthedocs.io/en/stable/) is one of the many continuous delivery tools available
* [Helm](https://helm.sh/) can be used for deploying standardized, pre-packaged, applications
* [KEDA](https://keda.sh/) for auto-scaling pods, e.g. based on the number of events in queue
* [Fluentd](https://www.fluentd.org/) for log collection
* [Firecracker](https://firecracker-microvm.github.io/) can be used as a high security container runtime 