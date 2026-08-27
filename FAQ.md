#### Where can I learn more about helm?
<details open>
<summary><b>Answer</b></summary>

There are plenty of resources on the web, but here are two to get started:

* https://helm.sh/docs/intro/introduction
* https://helm.sh/docs/intro/CheatSheet
</details>

#### How to fix missing panel data in Strimzi's dashboards?
<details>
<summary><b>Answer</b></summary>

Depending on the setup, some dashboard panels like Memory Usage may have missing data due a missing `container` label not being found or populated from cAdvisor metrics. The following provides a quick workaround for the more common panels.

📈 **<ins>Memory Usage</ins>**

Replace:

```sql
sum(container_memory_usage_bytes{namespace="$kubernetes_namespace",pod=~"$strimzi_cluster_name-$kraft_node",container="kafka"}) by (pod)
```

With (Update broker/controller names if needed):

```sql
sum(
  container_memory_usage_bytes{
    namespace="$kubernetes_namespace",
    pod=~"$strimzi_cluster_name-(broker|kraft-controller)-.*"
  }
) by (pod)
```

📈 **<ins>CPU Usage</ins>**

Replace:

```sql
sum(rate(container_cpu_usage_seconds_total{namespace="$kubernetes_namespace",pod=~"$strimzi_cluster_name-$kraft_node",container="kafka"}[5m])) by (pod)
```

With (Update broker/controller names if needed):

```sql
sum(
  rate(
    container_cpu_usage_seconds_total{
      namespace="$kubernetes_namespace",
      pod=~"$strimzi_cluster_name-(broker|kraft-controller)-.*"
    }[5m]
  )
) by (pod)
```

📈 **<ins>Open File Descriptors</ins>**

**NOTE:** This one should now be fixed in the strimzi-cluster 0.3.0 version of the chart since it is not a cAdvisor metric. It's kept here only for historical reference.

Replace:

```sql
sum(process_open_fds{namespace="$kubernetes_namespace",kubernetes_pod_name=~"$strimzi_cluster_name-$kraft_node",container="kafka"}) by (kubernetes_pod_name)
```

With (Update namespace name if needed):

```sql
sum(
  process_open_fds{
    namespace="strimzi",
    strimzi_io_component_type="kafka"
  }
) by (kubernetes_pod_name)
```

</details>

#### How can I delete a stuck Strimzi CR?
<details>
<summary><b>Answer</b></summary>

Edit the CR's definition in the cluster, and remove the section called `finalizers`. Usually when this is needed, it will delete itself after you remove this section and anything else that was pending in relation to this, for example, a CRD pending removal which was blocked by this CR.
</details>