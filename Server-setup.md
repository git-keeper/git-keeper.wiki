# Server Setup

This guide details how to set up a server to run git-keeper. The guide assumes
you are starting with a Debian Jessie minimal netinstall
installation. git-keeper should work with any Linux distribution, but the setup
details might be slightly different.

## Quick Start

Here is an overview of the steps necessary to get a git-keeper server up and
running. Follow these if you have done it before and just need a refresher, or
you are experienced with Linux system administration and do not need specific
instructions. Skip to the next section for more detailed instructions.

These instructions assume you have a dedicated server with a Debian
installation and a working SSH server.

* Create the following users:
    * `keeper`. Must be in the `keeper` group.
* Edit `/etc/ssh/sshd_config`
    * Remove ecdsa and ed25519 host keys. They do not work with paramiko <= 1.16
    * Disallow the user `keeper` to log in via SSH: `DenyUsers keeper`
* Install `sudo`, `python3`, and `python3-pip`
* Install `git-keeper-server` using `pip3`
* Configure `sudo` so that `keeper` can run any command without a password
* Create `server.cfg`
* Create `faculty.csv`
* Create a user systemd service to automatically start gkeepd


### Requirements

git-keeper requires a server running a Linux operating system which is
dedicated to running git-keeper. The server must allow incoming SSH traffic 
and it must have access to an SMTP server. 

A minimal Debian installation provides a stripped down and stable system which
is well suited to running git-keeper. Tests are run within Docker containers,
so any dependencies required for testing student code will be handled by Docker.
 
The guide assumes you have installed Debian from the minimal network
installation media and that you have enabled the SSH server.

Other Linux distributions will work as well but some of the following steps may
be a little different.

### Create the Keeper User

The `keeper` user is the user that will run the git-keeper server process. **This
user will have root privileges.**

Create the user. Be sure to choose a strong password:
 
```
adduser keeper
```

Ensure that `keeper` is also in the group `keeper`. This command shows the
groups that `keeper` is in:

```
groups keeper
```

### Configure SSH

Edit `/etc/ssh/sshd_config`. git-keeper clients use paramiko for 
communication over SSH, and paramiko only works with RSA and DSA 
host keys. So you will need to comment the others out. Edit the 
HostKeys section so that it looks like this:

```
HostKey /etc/ssh/ssh_host_rsa_key
HostKey /etc/ssh/ssh_host_dsa_key
#HostKey /etc/ssh/ssh_host_ecdsa_key
#HostKey /etc/ssh/ssh_host_ed25519_key
```

The `keeper` user has elevated privileges, so nobody should be able to SSH to
the server as that user. Add this line to the file to prevent this:
 
```
DenyUsers keeper
```

Now restart the SSH server:

```
systemctl restart ssh.service
```

### Install Software

Install the following Debian packages:

```
apt-get install python3 python3-pip sudo libpam-systemd
```

Install git-keeper:

```
pip3 install git-keeper-server
```

### Configure `sudo`

The `keeper` user needs to be able to run a number of commands as root. Create
a `sudo` configuration for `keeper`:

```
visudo -f /etc/sudoers.d/keeper
```

Add the following line to the configuration:

```
keeper ALL = (root) NOPASSWD: ALL
```

### Create `server.cfg`

There must be a file named `server.cfg` in the `keeper` user's home
directory. This is the configuration file for the server.

`server.cfg` has three sections: `[server]`, `[email]`, and `[gkeepd]`.

#### `[server]`

The `[server]` section has a single required parameter `hostname`, which is the hostname of the server.

#### `[email]`

The `[email]` section is also required. The following parameters are required:

```
from_name: <name that the emails will be from>
from_address: <email address that the emails come from>
smtp_server: <hostname of the SMTP server>
smtp_port: <SMTP server port>
```

The following parameters are optional:

```
use_tls: <true or false, defaults to true>
email_username: <username for the SMTP server>
email_password: <password for the SMTP server>
```

#### `[gkeepd]`

The `[gkeepd]` section is optional. Below are the allowed parameters and their defaults:

```
test_thread_count: 4
keeper_user: keeper
keeper_group: keeper
faculty_group: faculty
student_group: student
```

### Create `faculty.csv`

There also must be a file named `faculty.csv` in the `keeper` user's home
directory. This file specifies all the faculty members that will be using
the server.

Each line of the file must be in the following format:

```
<last name>,<first name>,<email address>
```

Each time `gkeepd` is started it reads `faculty.csv`. If any faculty have been
added that do not already exist on the server, `gkeepd` will create a new
account on the server for each new faculty member, and send each faculty member
an email with login details.

Each faculty member's username on the server will be the username portion of
their email address.

### Using a `systemd` service

It is highly recommended that you run `gkeepd` as a `systemd` service so that it automatically starts on boot.

#### Creating the Service

As `keeper`, create the file `~/.config/systemd/user/gkeepd.service` with the following contents:

```
[Unit]
Description=git-keeper server

[Service]
Type=simple
ExecStart=/usr/local/bin/gkeepd

[Install]
WantedBy=default.target
```

This assumes that `gkeepd` was installed at `/usr/local/bin/gkeepd`. Type `which gkeepd` to see where the executable is on your system and adjust the path if necessary.

#### Enabling and Starting the Service

Enable:

```
systemctl --user enable gkeepd.service
```

Start:

```
systemctl --user start gkeepd.service
```

Check that it is running:

```
systemctl --user status gkeepd.service
```

You can also look at `~keeper/gkeepd.log` to check on the status of the daemon.
