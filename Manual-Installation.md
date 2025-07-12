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
sudo chown -R $USER:$USER /app
```  
## Step 2: Install Autocaliweb Application  
Run the installation script as the root user or as a sudo user.  
```
cd /app/autocaliweb
chmod +x scripts/manual_install_acw.sh
./scripts/manual_install_acw.sh
```

The installation script will:

* Create the required directory structure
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

Run the uninstallation script as the root user or as a sudo user.  
```
cd /app/autocaliweb
chmod +x scripts/Uninstall_acw.sh
./scripts/Uninstall_acw.sh
```