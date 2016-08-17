# Client Setup

This guide details how to setup a faculty machine to use the git-keeper client.

## Installation

Install the package with pip:

```
pip3 install git-keeper-client
```

If you are on Linux you may need to install (FIXME - paramiko dependencies) as well for paramiko.

## Configuration

There must be a configuration file at `~/.config/git-keeper/client.cfg`.

`client.cfg` requires a section called `[server]` which defines the hostname of the server, your faculty username on the server, and optionally the SSH server's port number which defaults to 22.

Here is an example `client.cfg`:

```
[server]
host = gitkeeper.myhostname.com
username = myfacultyusername

# optional
ssh_port = 22
```

## Usage

Now you should be able to run `gkeep` commands. Running `gkeep` without any arguments will display a usage message.