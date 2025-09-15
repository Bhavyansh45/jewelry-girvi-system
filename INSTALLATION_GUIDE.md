# Jewelry Girvi System - Installation Guide

## System Requirements

### Minimum Requirements
- **Operating System**: Windows 10, macOS 10.15, or Ubuntu 18.04+
- **Processor**: Intel Core i3 or AMD equivalent
- **Memory**: 4GB RAM
- **Storage**: 2GB free disk space
- **Display**: 1024x768 resolution
- **Internet**: Required for license activation and updates

### Recommended Requirements
- **Operating System**: Windows 11, macOS 12+, or Ubuntu 20.04+
- **Processor**: Intel Core i5 or AMD equivalent
- **Memory**: 8GB RAM
- **Storage**: 5GB free disk space
- **Display**: 1920x1080 resolution
- **Internet**: High-speed internet connection

## Installation Methods

### Method 1: Desktop Application (Recommended)

#### Windows Installation
1. **Download**: Download `Jewelry-Girvi-System-Setup.exe` from your provider
2. **Run Installer**: Double-click the installer file
3. **User Account Control**: Click "Yes" when prompted by Windows
4. **Setup Wizard**: Follow the installation wizard:
   - Accept the license agreement
   - Choose installation directory (default: `C:\Program Files\Jewelry Girvi System`)
   - Select components to install
   - Create desktop shortcut
   - Create start menu entry
5. **Complete Installation**: Click "Install" to begin installation
6. **Finish**: Click "Finish" when installation is complete

#### macOS Installation
1. **Download**: Download `Jewelry-Girvi-System.dmg` from your provider
2. **Open DMG**: Double-click the DMG file to mount it
3. **Drag to Applications**: Drag the application to the Applications folder
4. **Eject DMG**: Eject the DMG file
5. **First Launch**: Right-click the app and select "Open" (bypass Gatekeeper)
6. **Security**: Click "Open" when prompted by macOS security

#### Linux Installation
1. **Download**: Download `Jewelry-Girvi-System.AppImage` from your provider
2. **Make Executable**: Run `chmod +x Jewelry-Girvi-System.AppImage`
3. **Run Application**: Double-click the AppImage or run from terminal
4. **Desktop Integration**: Right-click and select "Add to Desktop" for easy access

### Method 2: Portable Version

#### Windows Portable
1. **Download**: Download `Jewelry-Girvi-System-Portable.exe`
2. **Extract**: Extract to desired location
3. **Run**: Double-click the executable to start
4. **No Installation**: No system installation required

#### Cross-Platform Portable
1. **Download**: Download the portable package
2. **Extract**: Extract to desired location
3. **Run**: Execute the main application file
4. **Self-Contained**: All dependencies included

## First Time Setup

### 1. License Activation
1. **Launch Application**: Start the Jewelry Girvi System
2. **License Screen**: Enter your license key when prompted
3. **Validation**: System will validate your license online
4. **Activation**: License will be activated for your hardware

### 2. Admin Account Creation
1. **Admin Setup**: Create your first admin user account
2. **User Details**: Enter admin name, email, and password
3. **Security**: Choose a strong password
4. **Confirmation**: Confirm your account details

### 3. Business Configuration
1. **Business Information**: Enter your business details:
   - Business name
   - Address
   - Phone number
   - Email
   - Website (optional)
2. **Currency Settings**: Set your local currency
3. **Tax Configuration**: Configure tax rates if applicable
4. **Logo Upload**: Upload your business logo

### 4. Data Migration (Optional)
1. **Migration Wizard**: Use the built-in migration tools
2. **Data Import**: Import existing customer and jewelry data
3. **Validation**: Validate imported data
4. **Completion**: Complete the migration process

## Configuration

### Database Setup
The system uses SQLite database by default:
- **Location**: `%APPDATA%\JewelryGirviSystem\local.db` (Windows)
- **Location**: `~/Library/Application Support/JewelryGirviSystem/local.db` (macOS)
- **Location**: `~/.local/share/JewelryGirviSystem/local.db` (Linux)

### Backup Configuration
1. **Automatic Backups**: Enable automatic daily backups
2. **Backup Location**: Choose backup storage location
3. **Retention Policy**: Set backup retention period
4. **Cloud Backup**: Configure cloud backup (optional)

### Network Configuration
1. **Port Settings**: Default port 3000 (configurable)
2. **Firewall**: Configure firewall rules if needed
3. **SSL/TLS**: Enable HTTPS for secure connections
4. **Remote Access**: Configure remote access if required

## Troubleshooting Installation

### Common Issues

#### Installation Fails
1. **Check Requirements**: Verify system meets minimum requirements
2. **Administrator Rights**: Run installer as administrator
3. **Antivirus**: Temporarily disable antivirus software
4. **Disk Space**: Ensure sufficient disk space available
5. **Previous Installation**: Uninstall previous versions completely

#### Application Won't Start
1. **Dependencies**: Install required system dependencies
2. **Permissions**: Check file and folder permissions
3. **Port Conflict**: Ensure port 3000 is not in use
4. **Firewall**: Check firewall settings
5. **Log Files**: Check application log files for errors

#### License Activation Issues
1. **Internet Connection**: Ensure stable internet connection
2. **License Key**: Verify license key format and validity
3. **Hardware Changes**: Contact support if hardware changed
4. **License Server**: Check if license server is accessible

#### Performance Issues
1. **System Resources**: Close other applications
2. **Database Size**: Optimize database if very large
3. **Memory Usage**: Increase system memory if needed
4. **Storage**: Ensure sufficient storage space

### Getting Help

#### Support Channels
- **Email Support**: support@jewelrygirvi.com
- **Phone Support**: +91-XXX-XXX-XXXX
- **Online Documentation**: https://jewelrygirvi.com/docs
- **Video Tutorials**: https://jewelrygirvi.com/tutorials
- **Community Forum**: https://jewelrygirvi.com/community

#### Log Files
Application log files are located at:
- **Windows**: `%APPDATA%\JewelryGirviSystem\logs\`
- **macOS**: `~/Library/Logs/JewelryGirviSystem/`
- **Linux**: `~/.local/share/JewelryGirviSystem/logs/`

#### System Information
When contacting support, provide:
- Operating system version
- Application version
- Error messages
- Log file contents
- System specifications

## Uninstallation

### Windows Uninstallation
1. **Control Panel**: Go to Control Panel → Programs → Uninstall
2. **Select Application**: Find "Jewelry Girvi System"
3. **Uninstall**: Click "Uninstall" and follow prompts
4. **Data Retention**: Choose whether to keep data files
5. **Complete**: Restart computer if prompted

### macOS Uninstallation
1. **Applications Folder**: Open Applications folder
2. **Delete App**: Drag "Jewelry Girvi System" to Trash
3. **Empty Trash**: Empty the Trash
4. **Data Cleanup**: Remove data files from Library folder
5. **Restart**: Restart computer

### Linux Uninstallation
1. **Remove AppImage**: Delete the AppImage file
2. **Remove Desktop Entry**: Remove desktop shortcut
3. **Data Cleanup**: Remove data files from home directory
4. **Dependencies**: Remove any installed dependencies

## Updates

### Automatic Updates
1. **Check for Updates**: System checks for updates automatically
2. **Download Updates**: Updates are downloaded in background
3. **Install Updates**: Updates are installed automatically
4. **Restart Application**: Application restarts with new version

### Manual Updates
1. **Download Update**: Download latest version from website
2. **Backup Data**: Create backup of current data
3. **Install Update**: Run the update installer
4. **Verify Installation**: Verify update was successful

### Update Settings
1. **Auto-Update**: Enable/disable automatic updates
2. **Update Channel**: Choose stable or beta updates
3. **Update Schedule**: Set update schedule preferences
4. **Notification Settings**: Configure update notifications

## Security Considerations

### Data Protection
1. **Local Storage**: All data stored locally on your computer
2. **Encryption**: Database files are encrypted
3. **Access Control**: User-based access control
4. **Backup Security**: Encrypted backup files

### Network Security
1. **Local Network**: Application runs on local network only
2. **Firewall**: Configure firewall rules appropriately
3. **SSL/TLS**: Use HTTPS for secure connections
4. **VPN**: Use VPN for remote access

### User Security
1. **Strong Passwords**: Use strong, unique passwords
2. **User Roles**: Assign appropriate user roles
3. **Session Management**: Automatic session timeout
4. **Audit Logs**: Track user activities

## Conclusion

This installation guide provides comprehensive instructions for installing and configuring the Jewelry Girvi System. Follow the steps carefully and refer to the troubleshooting section if you encounter any issues.

For additional support, please contact our support team or refer to the online documentation.

---

© 2024 Jewelry Girvi System. All rights reserved.
