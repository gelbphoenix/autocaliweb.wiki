# Manual Installation Guide for Autocaliweb  
  
This guide provides instructions for installing Autocaliweb manually on Linux systems without Docker.  
  
## Prerequisites  
  
- Linux system (Ubuntu/Debian recommended)  
- Python 3.8 or higher  
- Git  
- SQLite3  
- Curl  
- Root/sudo access for initial setup  
  
## Two-Stage Installation Process  
  
Autocaliweb manual installation uses a two-stage approach to handle permission requirements safely:  
  
1.  **Stage 1**: Run `prep_autocaliweb.sh` as root to create system directories.  
2.  **Stage 2**: Run `install_autocaliweb.sh` as a regular user to install the application.  
  
## Step 1: Clone Autocaliweb Source Code  
  
The application **MUST** be installed in the specific path `/app/autocaliweb`. This is required to mimic the directory structure used inside Docker containers until hardcoded path issues are resolved.  
  
```bash  
sudo git clone https://github.com/gelbphoenix/autocaliweb.git /app/autocaliweb
sudo chown -R $USER:$USER /app/autocaliweb
```  
## Step 2: Prepare System Directories (Stage 1)  
  
Navigate to the cloned directory and run the preparation script as root. This script will create necessary system-level directories and set appropriate permissions.
  
```
cd /app/autocaliweb
sudo chmod +x scripts/prep_autocaliweb.sh
sudo ./scripts/prep_autocaliweb.sh
```  
This creates the required directory structure:

`/app/autocaliweb` - Main application directory (*created using git*)  
`/config` - Configuration and database storage  
`/calibre-library` - Calibre library location  
`/acw-book-ingest` - Book ingestion directory  
  
These paths are hardcoded in the Python scripts and shell scripts that make up Autocaliweb. The hardcoded nature of these paths is a design choice that simplifies the Docker container setup, as it provides a consistent and predictable filesystem layout within the container. While they are configurable via the `dirs.json` file, the default values and the initial setup scripts explicitly refer to these absolute paths. This is why, in your manual installation, ***you need to ensure these directories exist and have the correct permissions***. You will have the chance to change some of these settings after the setup (*ex. if you have Calibre already installed, the setup will detect and utilize it*).   


### Step 3: Install Autocaliweb Application (Stage 2)  
Run the main installation script as a regular user. This script will handle the application-specific setup.  
```
cd /app/autocaliweb
chmod +x scripts/install_autocaliweb.sh
./scripts/install_autocaliweb.sh
```

The installation script will:

* Install system dependencies  
* Create Python virtual environment  
* Install Python dependencies  
* Optionally install Calibre and Kepubify  
* Configure databases and binary paths  
* Create systemd service  
* Set up configuration files  



## Starting Autocaliweb  
 ### Using Systemd (Recommended)  
```
sudo systemctl start autocaliweb
sudo systemctl status autocaliweb
```
### Manual Start
```
/app/autocaliweb/start_autocaliweb.sh
```
### Access  
Open your browser and navigate to **`http://localhost:8083`**  

Default credentials:  

* Username: **`admin`**  
* Password: **`admin123`**  
  
### Configuration  
* Main configuration: `/config/app.db`  
* Directory configuration: `/app/autocaliweb/dirs.json`  
* Logs: Check with `sudo journalctl -u autocaliweb -f`  
   
## Troubleshooting  
### Common Issues  
1. **Permission Errors**: Ensure **`prep_autocaliweb.sh`** was run as root first  
2. **Missing Dependencies**: The script will check and install required packages  
3. **Database Errors**: Check **`/config/app.db`** permissions and existence  
4. **Port Conflicts**: Ensure port 8083 is not in use by another service  
  
### Manual Path Fixes
If you encounter hardcoded path errors, you may need to update:  
* `scripts/acw_db.py` schema path  
* Create missing directories manually  
* Check file permissions  
 
# Uninstallation
To remove Autocaliweb:

## Stop the service  
```bash
sudo systemctl stop autocaliweb
sudo systemctl disable autocaliweb
```
## Remove systemd service  
```
sudo rm /etc/systemd/system/autocaliweb.service  
sudo systemctl daemon-reload  
 ``` 
## Remove directories (optional - this will delete all data)  
```
sudo rm -rf /app/autocaliweb /config /calibre-library /acw-book-ingest
```  