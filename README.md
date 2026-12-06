# Automate Debian VM creation with Ansible

Spin up Debian VMs on my laptop with libvirt and Ansible. Every VM is described in `vm-config.yml`, and one playbook run creates the network and all the VMs.

## Requirements

- libvirt, `virt-install` and `qemu-img` on the host
- [uv](https://docs.astral.sh/uv/) to manage Python and Ansible
- an SSH key pair, if you use the default cloud-init template (see [Templates](#templates))

## Setup

```bash
uv sync
uv run ansible-galaxy collection install -r requirements.yml
```

## Adding a VM

Add an entry under `vms` in `vm-config.yml`:

```yaml
  - name: vm-3
    network: b2b-lab
    ip: 192.168.123.203
```

The IP has to be in the network's subnet but outside its DHCP range (`.1` to `.199` for `b2b-lab`). Anything from `vm_defaults` (memory, vcpus, disk size...) can be overridden per VM.

## Templates

Everything that ends up in a VM or a network comes from a template in `templates/`, and `vm-config.yml` says which one to use:

- `user_data_file`: the cloud-init user-data (users, packages, SSH keys...). The default, `default-ansible.yml.j2`, creates an `ansible` user with sudo and your public key from `ssh_public_key_file`.
- `network_config_file`: the cloud-init network config. The default gives the VM its fixed `ip`.
- `xml_file` (on a network): the libvirt network definition.

The first two are in `vm_defaults`, so a single VM can use its own template. Settings a template needs only have to be in the config if that template uses them: `ssh_public_key_file` (and so the SSH key pair) is only needed because the default user-data reads it. A template that sets a password instead doesn't need a key at all.

## Running it

```bash
uv run ansible-playbook automate-vm.yml --ask-become-pass
```

It needs sudo because the disks are written to `/var/lib/libvirt/images`. VMs that already exist are left alone, so you can re-run it after adding a new one.

Once it's done:

```bash
ssh -i ~/.ssh/id_ed25519_b2b ansible@192.168.123.201
```

## Deleting everything

```bash
uv run ansible-playbook destroy-vm.yml --ask-become-pass
```

This removes the VMs, their disks and the networks from `vm-config.yml`, and forgets their SSH host keys (a recreated VM gets the same IP but a new key). The downloaded base image is kept so the next run is faster; add `-e delete_base_images=true` to remove it too.

To delete just one VM and keep the network:

```bash
uv run ansible-playbook destroy-vm.yml --ask-become-pass -e vm_name=vm-1
```

Remove it from `vm-config.yml` as well, otherwise the next run recreates it.
