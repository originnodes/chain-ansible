# chain-ansible

Ansible roles for bringing up validator hosts on bare metal: hardened base image,
firewall, node user, systemd unit, and log shipping.

Roles are idempotent and the unit files are templated per network so one tree
covers several chains without copies.

    ansible-playbook -i inventory/hosts.yml site.yml --check
