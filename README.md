# DEHU_Alexis_px

Ansible automation for LXC container deployment on pve.admx.osef.

## Usage

```bash
ansible-playbook playbook.yml      # deploy
ansible-playbook playbook-api.yml  # deploy via api
ansible-playbook no-playbook.yml   # revert all
```

## Configuration

Edit `group_vars/all.yml`:

| Variable | Description |
|----------|-------------|
| `ct_id` | ct vmid |
| `ct_name` | hostname |
| `ct_ip` | internal ip |
| `ct_template` | lxc template |
| `ct_memory` | ram (MB) |
| `ct_cores` | cpu cores |
| `ct_disk` | disk size (GB) |
| `ct_password` | root password |
| `ct_ssh_pubkey` | ssh public key path (optional) |
| `ct_ssh_dnat_port` | external SSH port |
| `public_interface` | public nic |
| `internal_bridge` | internal bridge |
| `ssl_cert`, `ssl_key` | ssl certificate paths |

You can also override variables with `-e`:
```bash
ansible-playbook playbook.yml -e "ct_id=103 ct_name=ct3 ct_ip=10.0.0.4 ct_ssh_dnat_port=20003"
ansible-playbook playbook.yml -e "ct_template=debian-12-standard_12.2-1_amd64.tar.zst"
ansible-playbook playbook.yml -e "public_interface=eth0 internal_bridge=vmbr1"
ansible-playbook playbook.yml -e "ct_ssh_pubkey=~/.ssh/id_rsa.pub"
```
