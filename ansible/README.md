# Deploy CRC cloud directly on CRC host

## Introduction

The CRC cloud tool deploys the CRC host using its own binary, but it
requires access to the cloud provider credentials. That functionality
is useless when the CRC cloud needs to be used in external CI, where
the crc-cloud tool can not be used - especially when the CI is responsible
to check how many VMs are spawned or checking job results.

## CRC QCOW2 image

There is a simple way to bootstrap the CRC without using the crc-cloud
tool and upload it to your cloud provider:

- download libvirt bundle (you can see url when crc is in debug mode)
- extract libvirt bundle using tar command with zst:

```shell
tar xaf crc_libvirt_$VERSION_amd64.crcbundle
```

- upload crc.qcow2 image to your cloud provider
- take the id_ecdsa_crc file located in the root directory of
  the extracted crcbundle archive after unpacking the crcbundle file

## Bootstrap crc-cloud directly on host

Now after spawning VM using the `crc.qcow2` image:

- prepare `inventory.yaml` file:

```shell
CRC_VM_IP=<ip address>

cat << EOF > inventory.yaml
---
all:
  hosts:
    crc:
      ansible_port: 22
      ansible_host: $CRC_VM_IP
      ansible_user: core
      ansible_ssh_private_key_file: upacked_crcbundle_dir/id_ecdsa
  vars:
    alternative_domain: true
    pass_developer: 12345678
    pass_kubeadmin: 12345678
    pass_redhat: 12345678
    openshift_pull_secret: |
      < PULL SECRET >
EOF
```

- clone crc-cloud project

```shell
git clone https://github.com/crc-org/crc-cloud
```

- run playbook to bootstrap the container that later would start deploy-crc-cloud role

```shell
ansible-playbook -i inventory.yaml crc-cloud/ansible/playbooks/bootstrap.yaml
```

Then just wait until the bootstrap container finish :)
You can follow Ansible execution steps by checking the container logs
on the remote CRC host:

```shell
sudo podman logs -f crc-cloud-bootstrap
```

## IPv6 single-stack cluster network (experimental)

Set `use_ipv6: true` to switch the cluster network to IPv6 single-stack
before kubelet starts for the first time. The default addressing follows
the uni04delta-ipv6 CI job: pods `fd01::/48`, services `2620:cf:cf:cf03::/112`,
node `2620:cf:cf:cf02::11/64`. See the `ipv6_*` variables in
`roles/deploy-crc-cloud/defaults/main.yaml`.

The role rewrites the static pod configuration and node/kubelet files,
then removes the IPv4 Services, pods and network state from etcd with a
temporary etcd container, so the cluster comes up IPv6-only. It restores
the cluster-version-operator Service after kubelet starts, because the
CVO cannot run without its serving cert and is what recreates the remaining
Services with IPv6 ClusterIPs. It writes the pull secret directly to
`/var/lib/kubelet/config.json`. dnsmasq also gets AAAA records for the
alternative domain so IPv6-only pods can reach the auth and console routes.
It runs only on a fresh VM: when kubelet is already running, the step
is skipped. A marker file prevents a later run with kubelet stopped from
repeating the destructive etcd cleanup. At the end the role checks that
Services and Pods have no IPv4 addresses.

Set `ipv6_sync_machine_config: true` to also patch MachineConfig objects and
MCD's local currentconfig and wait for all ClusterOperators and
MachineConfigPools. Changing MachineConfigs can make MCO reboot the node, so
this single-play flow can lose SSH and fail during verification. With the
default `false`, only kubelet files are written; MCO is not synced, may stay
degraded, and the role prints a warning.

Pods get no IPv4 connectivity; IPv4-only endpoints need NAT64.
