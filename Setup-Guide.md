## Set up

1. Install Docker via the Synology Package Manager (this should also create a folder called `docker`)
1. Create a user group called `docker` (via the web UI is fine)
1. Add your user (`Admin`) to the new `docker` user group
1. Copy and paste the contents of `docker-compose.yml`, `down.sh` and `setup-tun.sh` into the `docker` folder
1. Configure `setup-tun.sh` to run automatically at startup: Control Panel > Task Scheduler > Create > Triggered task. Configure to run as root and enter `/volume1/path/to/setup-tun.sh` as the User-defined script
1. ssh into your Synology NAS via `ssh admin@nas_ip_address_or_hostname` then enter your Admin password when prompted (same as web UI password)
1. Update `/var/run/docker.sock` so that it is owned by `root:docker` by running `sudo chmod root:docker /var/run/docker.sock`
1. Change directory to the `docker` directory via `cd /volume*/docker` and run `docker-compose up -d`
