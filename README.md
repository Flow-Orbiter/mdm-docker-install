# Raspberry Pi Docker & Compose Installer

This repository provides an automatic installation script for Docker and Docker Compose on Raspberry Pi devices.

## Usage


1. **Clone this repository on your Raspberry Pi:**
    ```sh
    git clone https://github.com/Flow-Orbiter/mdm-docker-install.git
    cd mdm-docker-install
    ```

2. **Automated one-liner:**
    You can make the script executable and run it as root in one step:
    ```sh
    sudo bash -c 'chmod +x install-docker.sh && ./install-docker.sh'
    ```

    Or, follow the manual steps below:

    - Make the script executable:
       ```sh
       chmod +x install-docker.sh
       ```
    - Run the script as root:
       ```sh
       sudo ./install-docker.sh
       # or, if you are already root
       ./install-docker.sh
       ```

The script will:
- Update your system
- Install Docker Engine and Docker Compose
- Enable and start the Docker service

## Verification
After installation, you can verify Docker and Docker Compose with:
```sh
docker --version
docker-compose --version
```

## Notes
- The script is intended for Raspberry Pi OS (Debian-based) systems.
- Internet connection is required for installation.
- If you encounter permission issues, ensure you are running the script as root.

## License
MIT
