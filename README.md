<!-- @format -->

<p><img src="https://code.benco.io/icon-collection/logos/ansible.svg" alt="ansible logo" title="ansible" align="left" height="60" /></p>

# Basic-Service
[![Galaxy Role](https://img.shields.io/ansible/role/d/0x0i/basic_service)](https://galaxy.ansible.com/ui/standalone/roles/0x0i/basic_service/)
[![GitHub release (latest)](https://badgen.net/github/release/O1labs/basic-service)](https://github.com/O1labs/basic-service/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

Configure and operate a basic cloud-native service: running anything from web3 blockchain clients to the immense app store of open-source ([Apache](https://projects.apache.org/projects.html), [CNCF](https://landscape.cncf.io/?group=projects-and-products&view-mode=grid) and beyond) services.

## Requirements

Match the runtime to `setup_mode`:

- `systemd`: Linux host
- `container`: Docker engine
- `k8s`: Kubernetes 1.19+ (stable Ingress API)
- `install`: no service runtime

Then install role dependencies:

```bash
ansible-galaxy install -r requirements.yml
```

See [requirements.yml](./requirements.yml).

## Role Variables

### Common

|       var       |                        description                         |     default      |
| :-------------: | :--------------------------------------------------------: | :--------------: |
|   _setup_mode_   |  infrastructure provisioning setup mode (`container, k8s, systemd, install`)  |   `undefined`    |
|     _name_      |                 name of service to deploy                  |    **required**    |
|     _command_     |             Command and arguments to execute on startup (omit in `container`/`k8s` to use the image ENTRYPOINT/CMD)              |    ` `    |
|     _image_     |             container image used by `container` and `k8s` modes              |    ` `    |
|     _user_     |             service user to setup              |    `<operating-user>`    |
|     _group_     |             service group to setup              |    `<operating-user>`    |
|    _config_     |  configuration files associated with the service to mount  |       `{}`       |
|   _config_env_   |  environment variables to set within the service runtime   |       `{}`       |
|     _ports_     |          listening port information for a service          |       `{}`       |
|    _data_dirs_    |  directory mappings to store service runtime/operational data |      `{}`      |
|  _host_data_dir_  |   host directory for general deployment operations    |    ``    |
| _setup_iptables_ | manage INPUT iptables rules for configured ingress ports | `false` |
|     _cpus_      |  CPU resources each deployed service can use (percentage for systemd; cores for containers and k8s)   |      `100`       |
|    _memory_     | available memory resources each deployed service can use |       `1G`       |
| _restart_policy_ |                  service restart policy                  | `on-failure` |
|   _uninstall_   |    whether to remove installed service and artifacts    |     `false`      |

### Container

|       var       |                        description                         |     default      |
| :-------------: | :--------------------------------------------------------: | :--------------: |
|     _network_mode_     |             container network to attach ([more info](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_container_module.html#parameter-network_mode)); ports are not published for `host`, `none` or `container:<name>`              |    `bridge`    |
|     _capabilities_     |             Linux capabilities to add, e.g. `NET_ADMIN`, `NET_RAW`              |    `[]`    |
|     _binary_url_     |             URL of the binary file or archive to download and bind-mount into the container              |    ` `    |
|     _binary_file_name_override_     |             Override the binary file name after moving it to the destination directory              |    ` `    |
|    _binary_strip_components_     | Strip NUMBER leading components/directories from file names on extraction | `0` |
|     _destination_directory_     |             host directory where the binary file will be placed after downloading/extracting              |    `/usr/local/bin`    |
|     _binary_app_path_     |             in-container mount path for the downloaded binary directory              |    `<destination_directory>`    |

### Systemd

|       var       |                        description                         |     default      |
| :-------------: | :--------------------------------------------------------: | :--------------: |
|     _binary_url_     |             URL of the binary file to download              |    ` `    |
|     _binary_file_name_override_     |             Override the binary file name after moving it to the destination directory              |    ` `    |
|    _binary_strip_components_     | Strip NUMBER leading components/directories from file names on extraction | `0` |
|     _destination_directory_     |             directory where the binary file will be placed after downloading/extracting              |    `/usr/local/bin`    |
|   _systemd_   |    custom service type & unit, service and install properties    |     `{}`      |
|   _systemd.enable_accounting_   |    enable systemd resource accounting (CPU, Memory, IO, Tasks, IP)    |     `true`      |
| _systemd_environment_directive_ | additional raw values for the systemd `Environment` directive | `""` |
|   _systemd.unit_path_   |    systemd unit directory used for rendering, drop-in pruning and uninstall    |     `/etc/systemd/system`      |
|   _systemd.prune_dropins_   |    remove `*.conf` drop-ins under `<name>.service.d` except names in `keep_dropins`, then reload and restart    |     `true`      |
|   _systemd.keep_dropins_   |    drop-in file names preserved across redeploys, e.g. `[operator.conf]`    |     `[]`      |

Redeploy rewrites `<name>.service`. Leftover `*.conf` files in `<name>.service.d/` still apply.

- Default prune deletes those files unless named in `systemd.keep_dropins`, then reloads and restarts
- Set `systemd.prune_dropins: false` to leave drop-ins alone
- Uninstall removes the drop-in directory

### Kubernetes (k8s)

Set `KUBECONFIG` and, if needed, `KUBE_CONTEXT`.

Uses the Common vars. Chart knobs (`helm_*`, `k8s_*`) are in [helm/README.md](./helm/README.md).

## Containerized Apps
- [O1 Containers](https://github.com/O1labs/containers)
- [Dockerhub](https://hub.docker.com/search?q=)
- [Quay.io](https://quay.io/search)

## Example Playbook

Swap `setup_mode` to change runtime. Molecule coverage: [tests/molecule/](./tests/molecule/).

### Container

```yaml
- name: Serve nginx
  hosts: web
  become: true
  roles:
    - role: basic-service
      vars:
        setup_mode: container
        name: nginx
        image: nginx:latest
        command: nginx -g "daemon off;"
        cpus: 0.5
        memory: 128M
        ports:
          http: { ingressPort: 8080, servicePort: 80 }
```

### Prometheus on systemd

```yaml
- hosts: monitoring
  become: true
  roles:
    - role: basic-service
      vars:
        setup_mode: systemd
        name: prometheus
        user: prometheus
        cpus: 50
        memory: 512M
        binary_url: https://github.com/prometheus/prometheus/releases/download/v2.47.0/prometheus-2.47.0.linux-amd64.tar.gz
        binary_strip_components: 1
        binary_file_name_override: prometheus
        command: /usr/local/bin/prometheus --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/var/lib/prometheus
        ports:
          http: { ingressPort: 9090, servicePort: 9090 }
        config:
          prometheus.yml:
            destinationPath: /etc/prometheus/prometheus.yml
            data: |
              global: { scrape_interval: 15s }
        data_dirs:
          data: { hostPath: /var/lib/prometheus, appPath: /var/lib/prometheus }
```

### Prometheus on Kubernetes

Set `KUBECONFIG` first. The image already starts Prometheus with `/etc/prometheus/prometheus.yml`.

```yaml
- hosts: localhost
  connection: local
  roles:
    - role: basic-service
      vars:
        setup_mode: k8s
        name: prometheus
        image: prom/prometheus:v2.47.0
        helm_namespace: monitoring
        cpus: 0.5
        memory: 512M
        ports:
          http: { ingressPort: 9090, servicePort: 9090 }
        config:
          prometheus.yml:
            destinationPath: /etc/prometheus/prometheus.yml
            data: |
              global: { scrape_interval: 15s }
        data_dirs:
          data: { hostPath: /tmp/prometheus, appPath: /prometheus }
        k8s_health_check_path: /-/healthy
```

### Ethereum (Sepolia)

```yaml
- name: Ethereum Sepolia stack
  hosts: sepolia_nodes
  become: true
  vars:
    ethereum_network: sepolia
    ethereum_data_root: /var/lib/ethereum
    jwt_path: "{{ ethereum_data_root }}/jwt.hex"
    ethereum_client: &ethereum_client
      setup_mode: systemd
      user: ethereum
  roles:
    - role: basic-service
      vars:
        <<: *ethereum_client
        name: reth
        host_data_dir: "{{ ethereum_data_root }}/{{ name }}"
        client_datadir: "{{ ethereum_data_root }}/{{ name }}/data"
        binary_url: https://github.com/paradigmxyz/reth/releases/download/v1.1.4/reth-v1.1.4-x86_64-unknown-linux-gnu.tar.gz
        binary_file_name_override: "{{ name }}"
        command: >
          /usr/local/bin/{{ name }} node --chain {{ ethereum_network }}
          --datadir {{ client_datadir }}
          --authrpc.jwtsecret {{ jwt_path }}
          --http --http.addr 127.0.0.1 --http.port 8545
          --metrics 0.0.0.0:9001
        cpus: 80
        memory: 8G
        data_dirs:
          chain:
            hostPath: "{{ client_datadir }}"
            appPath: "{{ client_datadir }}"
        ports:
          metrics: { ingressPort: 9001, servicePort: 9001 }

    - role: basic-service
      vars:
        <<: *ethereum_client
        name: lighthouse
        host_data_dir: "{{ ethereum_data_root }}/{{ name }}"
        client_datadir: "{{ ethereum_data_root }}/{{ name }}/data"
        binary_url: https://github.com/sigp/lighthouse/releases/download/v6.0.0/lighthouse-v6.0.0-x86_64-unknown-linux-gnu.tar.gz
        binary_file_name_override: "{{ name }}"
        command: >
          /usr/local/bin/{{ name }} bn --network {{ ethereum_network }}
          --datadir {{ client_datadir }}
          --checkpoint-sync-url https://checkpoint-sync.sepolia.ethpandaops.io
          --execution-endpoint http://127.0.0.1:8551
          --execution-jwt {{ jwt_path }}
          --http --http-address 127.0.0.1 --http-port 5052
          --metrics --metrics-address 0.0.0.0 --metrics-port 9002
        cpus: 50
        memory: 4G
        data_dirs:
          beacon:
            hostPath: "{{ client_datadir }}"
            appPath: "{{ client_datadir }}"
        ports:
          metrics: { ingressPort: 9002, servicePort: 9002 }
```

### Install / uninstall

```yaml
- hosts: all
  become: true
  roles:
    - role: basic-service
      vars:
        setup_mode: install
        name: jq
        binary_url: https://github.com/jqlang/jq/releases/download/jq-1.7.1/jq-linux-amd64
        binary_file_name_override: jq

- hosts: all
  become: true
  roles:
    - role: basic-service
      vars:
        setup_mode: install
        name: jq
        binary_url: https://github.com/jqlang/jq/releases/download/jq-1.7.1/jq-linux-amd64
        binary_file_name_override: jq
        uninstall: true
```

## License

MIT

## Author Information

This Ansible role was created in 2023 by O1.IO.

🏆 **always happy to help & donations are always welcome** 💸

- **ETH (Ethereum):** 0x781C5564c9B350db11171E06a09b2361CC6756c2

- **BTC (Bitcoin):** bc1qx6fa4hqz6nhc0put3rhzsk58nue7zpufpkhd6e

- **SOL (Solana):** 2UzF9wxhPSQMeL6DabQJ8Eq3q5wUBnf4Yp4LuJCWSD1J
