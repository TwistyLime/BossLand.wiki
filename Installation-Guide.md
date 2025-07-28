# Installation Guide

## System Requirements

### Minecraft Version Support
- **Supported Versions**: 1.16.1 - 1.21.5
- **Server Software**: Spigot, Paper, and compatible forks
- **Java**: Java 14+ recommended for newer Minecraft versions

### Dependencies
- **No external dependencies required** 
- Plugin is self-contained and ready to use

## Installation Steps

### 1. Download the Plugin
1. Visit the [SpigotMC resource page](https://www.spigotmc.org/resources/boss-land.127099/)
2. Click the **"Download Now"** button
3. Save the `bossland2.2-v1.16.1-v1.21.5.jar` file to your computer

### 2. Install on Your Server
1. **Stop your Minecraft server** if it's currently running
2. Navigate to your server's `plugins` folder
3. Copy `bossland2.2-v1.16.1-v1.21.5.jar` into the `plugins` folder
4. **Start your server**

### 3. Verify Installation
1. Check your server console for the startup message:
   ```
   [INFO] [BossLand] BossLand 2.2 has been enabled!
   ```
2. Run the command `/plugins` in-game or console to verify BossLand is listed and enabled
3. Check that a `BossLand` folder has been created in your `plugins` directory

## Post-Installation Setup

### Initial Configuration
After first startup, BossLand will create its configuration files:
- `plugins/BossLand/config.yml` - Main plugin configuration
- `plugins/BossLand/lang.yml` - Language translations for boss phrases
- `plugins/BossLand/save.yml` - Saved boss info defeated by players (Editing is not recommended)
- `plugins/BossLand/plugin.yml` - The plugin’s metadata file required by Bukkit/Spigot (Editing is not recommended)

- `plugins/BossLand/guide.yml` - Guide book pages data (Editing is not recommended)

### Default Settings
The plugin works with default settings immediately after installation. No additional configuration is required for basic functionality.

### Permissions Setup
By default, all players can interact with bosses. See [Commands & Permissions](#) for detailed permission configuration.

## Upgrading from Original Boss Land

### Coming from Boss Land (Original)
If you're upgrading from the original Boss Land plugin (version 0.8 or earlier):

1. **Backup your world** before upgrading
2. **Stop your server**
3. **Remove the old Boss Land jar** from your plugins folder
4. **Install Bossland 2.2** following the steps above
5. **Start your server**

### Data Migration
- **Boss progress**: Player progress will stay with the new version, if configuration files are in the same place
- **Custom items**: Existing boss items from the original plugin should remain functional
- **World structures**: Boss summoning structures built in the world will continue to work


## Verification Checklist

After installation, verify these features work:

- [ ] Plugin loads without errors in console
- [ ] `/plugins` shows BossLand as enabled
- [ ] Configuration files are generated
- [ ] No error messages related to BossLand in console

## Common Installation Issues

### Plugin Won't Load
**Symptoms**: BossLand doesn't appear in `/plugins` list
**Solutions**:
- Verify you're using a supported Minecraft version (1.16.1-1.21.5)
- Check server console for error messages
- Ensure you downloaded the correct version of the plugin
- Verify Java version compatibility

### Permission Errors
**Symptoms**: Console shows permission-related errors
**Solutions**:
- Ensure the server has write permissions to the plugins folder
- Check that the plugins/BossLand folder was created successfully
- Verify file permissions on the server

### Version Conflicts
**Symptoms**: Plugin conflicts or compatibility issues
**Solutions**:
- Remove old versions of Boss Land plugins
- Update server software to latest compatible version
- Check for conflicting plugins that might interfere

## Getting Help

If you encounter issues during installation:

1. **Check the console** for error messages
2. **Visit the [GitHub Issues](https://github.com/TwistyLime/BossLand/issues)** page
3. **Post on the [SpigotMC thread](https://www.spigotmc.org/resources/boss-land.127099/)**
4. **Include relevant information**:
   - Server version and software
   - Plugin version
   - Full error messages from console
   - Steps to reproduce the issue

---

**Next Steps**: After successful installation, check out the [Boss Guide](#) to learn about all available bosses and how to summon them!