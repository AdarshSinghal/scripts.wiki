# Details about this script
* Tested on Arch Linux with KDE 6.2.2 on November 3, 2024.
* Created at path `/home/adarsh/Documents/scripts/startup.sh`
* Useful for launching apps on start and closing it. This is how the app is being cached in memory. 
* Also, starting few podman containers.
* Select this sh file from KDE Settings > Autostart > Login Script

The content of sh file:-
```
#!/bin/sh

# Default settings
LOAD_APPS=true
START_CONTAINER=true

konsole -e bash -c 'podman ps'

# Function to start applications
start_apps() {
    # List of applications to launch
    apps=(
    "konsole"
    "dolphin"
    "chromium"
    "kate"
    "kolourpaint"
    "filezilla"
    "kwrite"
    "keysmith"
    "kalk"
    "elisa"
    "mpv"
    "vlc"
    )

    # Start applications if LOAD_APPS is true
    if $LOAD_APPS; then
        for app in "${apps[@]}"; do
            $app &
        done

        # Wait for a few seconds
        sleep 2

        # Kill applications
        for app in "${apps[@]}"; do
            pkill $app
        done
    fi
}

# Function to start Docker containers


start_containers() {
    DOCKER_VOLUMES="/mnt/Data/development/workspace/docker-desktop"

    if $START_CONTAINER; then
        # List of directories to start
        containers=("gitea" "database/mongo/mongo6ubi8" "database/mongo/mongo7ubi8")

        for container in "${containers[@]}"; do
            konsole -e bash -c "cd $DOCKER_VOLUMES/$container; podman-compose up -d" &
        done
    fi
}

# Execute functions
start_apps
start_containers

# Launch console with fastfetch
konsole -e bash -c 'fastfetch; read -p "Press any key to close..."'

```