# Basic Service Chart

Helm chart that supports a basic, cloud-native containerized app in Kubernetes.

Chart version `0.0.1` (`helm/Chart.yaml`).

## Role variables

With `setup_mode: k8s`, the role maps shared vars (`name`, `image`, `command`, `config`, `config_env`, `ports`, `data_dirs`, `cpus`, `memory`) into chart values, then installs the release. Set `helm_render_values_from_role: false` to deploy from `helm_values_path` alone. Chart-only keys can still be passed through that overlay.

`command` is split into chart `command`/`args` when it is a string. Non-empty `k8s_args` replaces the derived args. The reserved playbook key `args` is still accepted and takes precedence when set.

| var | description | default |
| :--- | :--- | :--- |
| `helm_chart_path` | Chart path; `helm`, `../helm`, and `../../helm` resolve to the role chart; other values go to Helm as-is | `helm` |
| `helm_namespace` | Namespace to deploy into; also rendered into chart values | `default` |
| `helm_create_namespace` | Create the target namespace during Helm install | `true` |
| `helm_wait` | Wait for chart resources to become ready | `true` |
| `helm_atomic` | Roll back failed installs and upgrades | `true` |
| `helm_timeout` | Timeout for Helm operations | `10m` |
| `helm_render_values_from_role` | Map shared role vars into chart values | `true` |
| `helm_values_path` | Optional values overlay merged after rendered values (relative paths resolve against the role) | `""` |
| `helm_rendered_values_path` | Destination for values rendered from role vars | `/tmp/<name>-helm-values.yaml` |
| `k8s_args` | Container argument list; empty derives args from a string `command` | `[]` |
| `k8s_deploy_stateful_set` | Render a StatefulSet instead of a Deployment | `false` |
| `k8s_min_replicas` | Minimum replica count | `1` |
| `k8s_max_replicas` | Maximum replica count | `1` |
| `k8s_hpa_enabled` | Enable the chart HPA | `false` |
| `k8s_hpa_target_cpu` | HPA target CPU utilization percentage | `50` |
| `k8s_health_check_path` | HTTP path for generated liveness/readiness probes | `/` |
| `k8s_liveness_probe` | Liveness probe override; empty dict keeps the generated HTTP probe | `{}` |
| `k8s_readiness_probe` | Readiness probe override; empty dict keeps the generated HTTP probe | `{}` |
| `k8s_service_type` | Service type | `ClusterIP` |
| `k8s_ingress_enabled` | Enable the chart ingress | `false` |
| `k8s_ingress_class` | Ingress class name | `nginx` |
| `k8s_ingress_host` | Ingress hostname; empty falls back to the service name | `""` |
| `k8s_service_monitor_enabled` | Enable the chart ServiceMonitor (requires Prometheus Operator CRDs) | `false` |
| `k8s_service_monitor_path` | Metrics path for the ServiceMonitor | `/metrics` |
| `k8s_labels` | Extra labels added to rendered resources | `{}` |
| `k8s_annotations` | Extra annotations added to the workload | `{}` |

## Values

Defaults below match `helm/values.yaml`. Keys used by templates but omitted from that file are still settable and listed with empty defaults.

| Name                  | Description                                                                                    |                             Type                              | Default | Required |
| --------------------- | ---------------------------------------------------------------------------------------------- | :-----------------------------------------------------------: | :-----: | :------: |
| name                  | The service name                                                                               |                           `string`                            | `foo-service` |   yes    |
| namespace             | Namespace within Kubernetes cluster to deploy                                                  |                           `string`                            |  `foo`  |   yes    |
| createNamespace       | Whether to create the cluster namespace if it does not exist                                   |                            `bool`                             | `true`  |    no    |
| image                 | Container image of service release                                                             |                           `string`                            | `nginx:1.27` |   yes    |
| command               | Container command/entrypoint override of service's base Docker image ENTRYPOINT                |                        `list(string)`                         |  `[]`   |    no    |
| args                  | Arguments to the command/entrypoint override                                                   |                        `list(string)`                         |  `[]`   |    no    |
| dockercfg             | When set, attach imagePullSecrets named `<name>-dockercfg` (or `<dockercfgOverride>-dockercfg`) |                           `string`                            |   ``    |    no    |
| dockercfgOverride     | Image pull secret name prefix; chart appends `-dockercfg`                                     |                           `string`                            |   ``    |    no    |
| imagePullSecrets      | Pod `imagePullSecrets` list of `{name: …}` entries; replaces dockercfg secrets when both are set |                        `list(object)`                         |         |    no    |
| nameOverride          | Chart name used by the `basic-service.fullname` helper (Helm test hook); workloads use `name`  |                           `string`                            |         |    no    |
| fullnameOverride      | Full name used by the `basic-service.fullname` helper (Helm test hook); workloads use `name`    |                           `string`                            |         |    no    |
| serviceAccountName    | k8s service account/policy to associate with service                                           | `string` (use value `default` if no service account required) |   ``    |    no    |
| serviceType           | Type of k8s service object to provision (i.e. ClusterIP, NodePort, LoadBalancer, ExternalName) |                           `string`                            |   ``    |    no    |
| servicePort           | Port incoming service traffic is directed to and mapped to `serviceTargetPort`                 |                           `string`                            |   ``    |    no    |
| serviceTargetPort     | Port service is listening on inside the container                                              |                           `string`                            |   ``    |    no    |
| extraPorts            | Extra service port entries appended to ClusterIP and headless Services                         |                        `list(object)`                         |         |    no    |
| nodePorts             | Map of NodePort Service definitions                                                            |                            `dict`                             |         |    no    |
| minReplicas           | Workload replica count and HPA minimum                                                         |                             `int`                             |   `1`   |    no    |
| maxReplicas           | Upper limit for the number of replicas to which the autoscaler can scale up                    |                             `int`                             |   `3`   |    no    |
| env.config            | Set of environment variables to inject into the service's container runtime                    |                            `dict`                             | `{PLACEHOLDER: placeholder}` |    no    |
| secretEnv             | Sensitive environment variables rendered into a Secret and injected into the container         |                            `dict`                             |  `{}`   |    no    |
| extraEnv              | Additional env entries (raw list) merged into the container env                                |                        `list(object)`                         |  `[]`   |    no    |
| resources             | Container resource requests and limits                                                         |                            `dict`                             |  `{}`   |    no    |
| containerSecurityContext | Container-level securityContext                                                             |                            `dict`                             |  `{}`   |    no    |
| initContainers        | Container definitions to execute during service initialization                                 |                            `dict`                             |  `{}`   |    no    |
| extraContainers       | Additional container definitions to include with service deployments                           |                            `dict`                             |  `{}`   |    no    |
| configMaps            | ConfigMap definitions to include with service deployments                                      |                            `dict`                             |  `{}`   |    no    |
| extraVolumes          | Additional volume definitions to include within service deployments                            |                            `dict`                             |  `{}`   |    no    |
| extraVolumeMounts     | Additional volumeMount definitions to attach to service containers                             |                            `dict`                             |  `{}`   |    no    |
| volumesFromConfigMaps | Additional volumes to provision based on defined configMaps                                    |                            `dict`                             |  `{}`   |    no    |
| labels                | Collection of metadata labels to assign to service deployments                                 |                            `dict`                             |  `{}`   |    no    |
| annotations           | Collection of metadata annotations to assign to service deployments                            |                            `dict`                             |  `{}`   |    no    |
| serviceRoles          | RBAC policies and associated service account bindings                                          |                            `dict`                             |  `{}`   |    no    |
| clusterRoles          | Cluster-scoped RBAC Role/Binding definitions                                                   |                            `dict`                             |         |    no    |
| deployStatefulSet     | Whether to deploy a service as a k8s StatefulSet or standard Deployment workload               |                            `bool`                             | `false` |    no    |
| podManagementPolicy   | StatefulSet pod management policy                                                              |                           `string`                            | `OrderedReady` | no |
| statefulSetOptions    | volume claim and other options associated with StatefulSet deployments                         |                            `dict`                             | `{name: data, mountPath: /data, pvcAccessMode: ReadWriteOnce, pvcStorageClass: gp3-ext4, pvcStorageCapacity: 1Gi}` |    no    |
| statefulSetOptions.name | Volume and `volumeClaimTemplate` name; mount name must match this value                     |                           `string`                            | `data`  |    no    |
| statefulSetOptions.mountPath | Container mount path for the StatefulSet volume                                          |                           `string`                            | `/data` |    no    |
| statefulSetOptions.pvcAccessMode | PersistentVolumeClaim access mode                                                     |                           `string`                            | `ReadWriteOnce` | no |
| statefulSetOptions.pvcStorageClass | PersistentVolumeClaim storage class name                                             |                           `string`                            | `gp3-ext4` | no |
| statefulSetOptions.pvcStorageCapacity | PersistentVolumeClaim storage request                                              |                           `string`                            |  `1Gi`  |    no    |
| statefulSetOptions.annotations | Optional annotations on the StatefulSet `volumeClaimTemplate`                          |                            `dict`                             |         |    no    |
| statefulSetOptions.selector | Optional label selector on the StatefulSet `volumeClaimTemplate`                         |                            `dict`                             |         |    no    |
| statefulSetOptions.accessMode | Legacy fallback for `pvcAccessMode`                                                    |                           `string`                            |         |    no    |
| statefulSetOptions.storageClass | Legacy fallback for `pvcStorageClass`                                                |                           `string`                            |         |    no    |
| statefulSetOptions.storageCapacity | Legacy fallback for `pvcStorageCapacity`                                            |                           `string`                            |         |    no    |
| deployStrategy        | The deployment strategy to use to replace existing pods with new ones                          |                            `dict`                             |  `{}`   |    no    |
| updateStrategy        | StatefulSet update strategy                                                                    |                            `dict`                             |  `{}`   |    no    |
| nodeSelector          | Pod nodeSelector                                                                               |                            `dict`                             |  `{}`   |    no    |
| affinity              | Pod affinity/anti-affinity                                                                     |                            `dict`                             |  `{}`   |    no    |
| tolerations           | Pod tolerations                                                                                |                        `list(object)`                         |  `[]`   |    no    |
| terminationGracePeriodSeconds | Pod termination grace period                                                         |                             `int`                             |  `30`   |    no    |
| persistentVolumeClaim | PersistentVolumeClaim objects created as `<name>-pvc` and mounted when `mountPath` is set      |                        `list(object)`                         |  `[]`   |    no    |
| persistentVolume      | PersistentVolume objects created by the chart                                                  |                        `list(object)`                         |  `[]`   |    no    |
| storageClass          | StorageClass objects created when an entry sets `create: true`                                 |                        `list(object)`                         |  `[]`   |    no    |
| hpa.enabled           | Enable HorizontalPodAutoscaler (also auto-enabled when `maxReplicas` > `minReplicas`)          |                            `bool`                             | `false` |    no    |
| hpa.targetCPUUtilizationPercentage | CPU utilization target for autoscaling v2                                             |                             `int`                             |  `50`   |    no    |
| hpa.targetMemoryUtilizationPercentage | Optional memory utilization target for autoscaling v2                              |                             `int`                             |         |    no    |
| hpa.metrics           | Additional HPA metric specs                                                                    |                             `list`                            |  `[]`   |    no    |
| targetCPUUtilizationPercentage | Deprecated: use `hpa.targetCPUUtilizationPercentage` instead                          |                             `int`                             |  `50`   |    no    |
| targetMemoryUtilizationPercentage | Deprecated: use `hpa.targetMemoryUtilizationPercentage` instead                    |                             `int`                             |         |    no    |
| livenessProbe         | Container liveness probe definition                                                          |                            `dict`                             |  `{}`   |    no    |
| readinessProbe        | Container readiness probe definition                                                         |                            `dict`                             |  `{}`   |    no    |
| startupProbe          | Container startup probe definition                                                           |                            `dict`                             |  `{}`   |    no    |
| livenessProbeRPCDaemon | Deprecated: use `livenessProbe` instead                                                     |                            `dict`                             |  `{}`   |    no    |
| readinessProbeRPCDaemon | Deprecated: use `readinessProbe` instead                                                   |                            `dict`                             |  `{}`   |    no    |
| ingress.enabled       | Whether to create an Ingress resource                                                        |                            `bool`                             | `false` |    no    |
| ingress.className     | Ingress class name                                                                             |                           `string`                            |         |    no    |
| ingress.annotations   | Ingress annotations                                                                            |                            `dict`                             |         |    no    |
| ingress.hosts         | Ingress host/path rules                                                                        |                        `list(object)`                         |         |    no    |
| ingress.tls           | Ingress TLS configuration                                                                      |                        `list(object)`                         |         |    no    |
| serviceMonitor.enabled | Whether to create a Prometheus Operator ServiceMonitor                                      |                            `bool`                             | `false` |    no    |
| serviceMonitor.port   | Service port name scraped by ServiceMonitor                                                    |                           `string`                            | `http`  |    no    |
| serviceMonitor.path    | Metrics path scraped by ServiceMonitor                                                        |                           `string`                            | `/metrics` | no    |
| serviceMonitor.interval | Scrape interval for ServiceMonitor                                                           |                           `string`                            | `30s`  |    no    |
| serviceMonitor.namespace | Namespace for the ServiceMonitor resource                                                  |                           `string`                            |         |    no    |
| serviceMonitor.labels | Extra labels on the ServiceMonitor                                                             |                            `dict`                             |         |    no    |
| serviceMonitor.annotations | Extra annotations on the ServiceMonitor                                                   |                            `dict`                             |         |    no    |
| serviceMonitor.jobLabel | Prometheus job label for the ServiceMonitor                                                  |                           `string`                            |         |    no    |
| serviceMonitor.endpoints | Custom scrape endpoint list (overrides default port/path endpoint)                          |                        `list(object)`                         |         |    no    |
| serviceMonitor.scrapeTimeout | Scrape timeout for ServiceMonitor endpoints                                            |                           `string`                            |         |    no    |
| serviceMonitor.scheme | Scrape scheme (`http` / `https`)                                                               |                           `string`                            |         |    no    |
| serviceMonitor.tlsConfig | TLS settings for scrape endpoints                                                           |                            `dict`                             |         |    no    |
| serviceMonitor.relabelings | Relabel configs for scrape endpoints                                                       |                             `list`                            |         |    no    |
| podDisruptionBudget   | PodDisruptionBudget settings (`minAvailable` / `maxUnavailable`)                               |                            `dict`                             |         |    no    |
