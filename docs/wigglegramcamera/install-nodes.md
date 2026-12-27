# Install the Nodes

## Prerequisites

- Ansible installed on your computer to steer the installations and later updates.
- The nodes are Raspberry Pis.
- Latest Trixie 64-bit Lite installed on every node. Use the RPi Imager to write the SD-cards. Enable SSH key-based login and set the hostnames to wiggle0, wiggle1, ...
- The nodes are accessible from your computer and the computer running the app by hostname/IP.

## Software Setup

### Assumptions

To keep the installation guide lean, the following assumptions are made. If you have a different setup, you need to adjust the installation procedure on your own.

- Your computer runs Linux. Windows is also OK, but we do not describe the installation here.
- Nodes use `pi` as their username.
- There are 4 camera nodes with hostnames numbered from 0, like wiggle0, wiggle1, ...
- Every node has the same configuration and uses a Raspberry Pi Camera Module 3.

### Prepare the Automated Installation using Ansible

Ensure you have Ansible installed:

```sh
ansible --version
```

Now create a working directory that will hold your configuration. You'll use it again when you need to update the nodes.

```sh
cd ~
mkdir ansible-wigglenodes
cd ansible-wigglenodes
```

Now create `hosts.ini` in the newly created directory.

::: code-group

```sh [hosts.ini]
[wigglenode] # group
wiggle0 ansible_user=pi software_sync_role=server device_id=0 camera=picam
wiggle1 ansible_user=pi software_sync_role=client device_id=1 camera=picam
wiggle2 ansible_user=pi software_sync_role=client device_id=2 camera=picam
wiggle3 ansible_user=pi software_sync_role=client device_id=3 camera=picam
```

:::

Now test that the nodes can be accessed using Ansible by sending a simple ping. It will send a ping-pong request to the group `wigglenode` defined in the `hosts.ini` inventory file.

```sh
ansible wigglenode -i hosts.ini -m ping
```

### Run the Automated Installation using Ansible

::: warning What the playbook changes on a node

- Wi-Fi and Bluetooth are disabled. Connect the nodes via Ethernet before you run it.
- A read-only overlay filesystem is enabled to protect the SD card. Changes you make on a node by hand are lost at the next reboot. The playbook disables the protection while it updates a node.

:::

Download the latest playbook into your working directory and change into it:

```sh
git clone https://github.com/photobooth-app/ansible.git
cd ansible
```

Run it with the `hosts.ini` you created above:

```sh
ansible-playbook playbooks/install_nodes.yaml -i ../hosts.ini
```

If, for any reason, you just want to run the playbook on one host instead of all the ones listed in `hosts.ini`, add the `--limit` parameter:

```sh
ansible-playbook playbooks/install_nodes.yaml -i ../hosts.ini --limit wiggle0
```

### Update the Nodes

Photobooth-App v10 requires wigglecam 0.5 on the nodes. To update, get the latest playbook and run it again:

```sh
cd ~/ansible-wigglenodes/ansible
git pull
ansible-playbook playbooks/install_nodes.yaml -i ../hosts.ini
```

The playbook pins the node version in `playbooks/roles/node/defaults/main.yaml`. Check `node_wigglecam_version` before updating. The current playbook installs `0.5.0`.

### Advanced Configuration

The node software reads its settings from `~/wigglecam-data/.env.node`, which the playbook writes on every run.
To change a setting, for example, to flip the image, edit the `content` block of the task "Create .env.node file in data directory" in `playbooks/roles/node/tasks/install.yaml` and run the playbook again:

```sh
camera_picamera2_flip_horizontal=true
camera_picamera2_flip_vertical=true
```
