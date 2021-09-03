## SSH Settings

Create a file `~/.ssh/config`:
```
AddKeysToAgent  yes
ServerAliveInterval 120 # This prevents the connection from timing out when there's no activity

Host prod
    Hostname metaspace2020.eu
    User ubuntu

# Repeat the "Host" section for other environments as needed.
```

Now you can type `ssh prod` instead of `ssh ubuntu@metaspace2020.eu`.

<a id="firewall" />

## Protect your dev environment with a firewall

[[Docker Dev Environments]] use default credentials for postgres, redis, etc. which is a significant security issue. The best solution is to set up a firewall so that the Docker-exposed ports aren't publicly accessible by default. [UFW](https://help.ubuntu.com/community/UFW) is a great option on Linux.

```bash
sudo apt install ufw
sudo ufw enable
sudo ufw default deny incoming
sudo ufw allow 22 comment SSH
sudo ufw allow from 172.19.0.0/24 comment "Allow docker connections to host"
sudo ufw status verbose # Show rules
```

## PyCharm file watcher for Black formatting

In Settings -> Tools -> File Watchers create a new watcher with these details:
* Name: `Black`
* File type: `Python`
* Scope: Create a new scope called `engine` that recursively includes these directories:
    * /metaspace/metaspace/engine/migrations
    * /metaspace/metaspace/engine/tests
    * /metaspace/metaspace/engine/scripts
    * /metaspace/metaspace/engine/sm
    * /metaspace/metaspace/recal
    * /metaspace/metaspace/python-client/metaspace
* Program: (path to the `black` executable. Run `which black` inside your conda environment to find it)
* Arguments: `--line-length 100 --skip-string-normalization --target-version py38 $FilePath$`
* Output paths to refresh: `$FilePath$`
* Working directory: `$ProjectFileDir$`
* * [ ] Auto-save edited files to trigger the watcher
* * [x] Trigger the watcher on external changes
* * [ ] Trigger the watcher regardless of syntax errors
* * [ ] Create output file from stdout
* Show console: `On error`

