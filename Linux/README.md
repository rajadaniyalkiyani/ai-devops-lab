# Linux Notes

**Topics covered**

- Users, permissions, commands
- Files and directory system, CLI
- Root access, links, sockets, hidden files
- Important directories of Linux
- Ports, sockets and protocols
- Nginx
- Disk check and killing processes
- Ownership and permissions
- Process and load commands, stress command
- Git commands, Docker commands

## Key concepts

- Linux is **case sensitive** (`File.txt` and `file.txt` are different files).
- `root` is the superuser with full access. Use `sudo` for admin tasks instead of logging in as root.
- Hidden files start with a dot (e.g. `.bashrc`, `.ssh`). Show them with `ls -a`.

## Important directories

| Directory | Purpose |
|-----------|---------|
| `/` | Root of the whole file system |
| `/home` | Home folders of normal users |
| `/root` | Home folder of the root user |
| `/etc` | Configuration files |
| `/var` | Variable data (logs in `/var/log`, web files in `/var/www`) |
| `/bin`, `/usr/bin` | User commands / binaries |
| `/sbin` | System admin binaries |
| `/tmp` | Temporary files |
| `/dev` | Device files |
| `/proc` | Running process and kernel info |
| `/opt` | Optional / third-party software |

## Basic commands

```bash
pwd                      # current directory
ls -la                   # list all files with details (incl. hidden)
cd /path                 # change directory
mkdir dir                # create directory
touch file.txt           # create empty file
cp a.txt b.txt           # copy
mv a.txt /tmp/           # move / rename
rm file.txt              # delete file
rm -r dir                # delete directory recursively
cat file.txt             # print file
less file.txt            # scroll through file
head -n 10 file.txt      # first 10 lines
tail -f /var/log/syslog  # follow a log live
grep "text" file.txt     # search inside a file
find / -name "file.txt"  # find files
```

## Users and groups

```bash
whoami                         # current user
id                             # uid, gid and groups
sudo adduser alice             # create user
sudo passwd alice              # set / change password
sudo usermod -aG devs alice    # add user to an existing group
sudo groupadd devs             # create group
sudo userdel alice             # delete user
```

## Ownership and permissions

Permission string example: `-rwxr-xr--`

| Part | Meaning |
|------|---------|
| `r` = 4 | read |
| `w` = 2 | write |
| `x` = 1 | execute |

Order is **user | group | others**.

```bash
chmod 755 script.sh        # rwxr-xr-x
chmod 400 key.pem          # read-only for owner (required for SSH keys)
chmod +x script.sh         # make executable
chown alice file.txt       # change owner
chown alice:devs file.txt  # change owner and group
chown -R alice dir/        # recursive
```

## Links

```bash
ln file.txt hardlink.txt       # hard link
ln -s file.txt softlink.txt    # symbolic (soft) link
```

- **Hard link**: another name for the same data. Survives deletion of the original.
- **Soft link**: a shortcut/pointer to a path. Breaks if the original is deleted.

## Ports, sockets and protocols

```bash
ss -tulnp                  # listening TCP/UDP ports with process
netstat -tulnp             # older alternative
curl http://localhost      # test a web server
```

| Port | Protocol / Service |
|------|--------------------|
| 22 | SSH |
| 80 | HTTP (web traffic) |
| 443 | HTTPS (secure traffic) |
| 3389 | RDP (Windows remote desktop) |
| 3306 | MySQL |

## Nginx

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx      # start on boot
sudo systemctl status nginx
```

- Default web root: `/var/www/html`
- Config: `/etc/nginx/nginx.conf`
- Test config: `sudo nginx -t`

## Disk commands

```bash
df -h              # disk usage per file system
du -sh folder/     # size of a folder
lsblk              # list block devices (disks and partitions)
free -h            # memory usage
```

## Processes and load

```bash
ps aux                   # all running processes
top                      # live process view
htop                     # nicer top (if installed)
uptime                   # load average
kill <PID>               # ask a process to stop
kill -9 <PID>            # force kill
pkill nginx              # kill by name
```

## Stress command (generate load for testing)

```bash
sudo apt install stress -y
stress --cpu 2 --timeout 60     # load 2 CPU cores for 60 seconds
```

Watch the effect with `top` or `uptime`. This is handy for testing Auto Scaling.

[⬅ Back to main README](../README.md)
