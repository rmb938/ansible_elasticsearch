# ansible_elasticsearch

> **Archived.** Elasticsearch and Kibana are now built as a Packer image:
> [`ubuntu-noble-lts-amd64-elasticsearch`](https://github.com/rmb938/proxmox-images/tree/main/ubuntu-noble-lts-amd64-elasticsearch)
> in [rmb938/proxmox-images](https://github.com/rmb938/proxmox-images).
> This repository is kept for reference only and is no longer maintained.

Ansible to Install [Elasticsearch](https://www.elastic.co/elasticsearch) on Ubuntu

## Run

```bash
ansible-playbook -i hosts site.yaml -v --diff
```
