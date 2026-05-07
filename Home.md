# FoliaEconomyX v2.0 - User Guide

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Configuration](#configuration)
- [Commands](#commands)
- [Permissions](#permissions)
- [PlaceholderAPI](#placeholderapi)
- [Troubleshooting](#troubleshooting)

---

## Overview

FoliaEconomyX is an advanced multi-currency economy plugin specifically designed for Folia servers. It provides a robust, thread-safe economy system with support for multiple currencies, donate currency protection, and seamless Vault integration.

### Key Features
- **Multi-Currency Support** - Create unlimited currencies
- **Donate Protection** - Triple confirmation for premium currencies
- **Thread-Safe** - Optimized for Folia's region-based threading
- **Dual Storage** - MySQL or YAML with automatic fallback
- **Vault Compatible** - Works with all Vault-dependent plugins
- **PlaceholderAPI** - Full integration with real-time top updates
- **Auto-Save** - Configurable intervals with backups
- **Baltop Caching** - High-performance leaderboards

---

## Installation

### Requirements
- **Server**: Folia 1.21+ or Paper 1.21+ (Folia-supported mode)
- **Java**: 21 or higher
- **Dependencies**: Vault (required), PlaceholderAPI (optional)

### Quick Setup

1. **Download Required Plugins**
   ```
   - FoliaEconomyX-2.0.0.jar
   - Vault.jar (required)
   - PlaceholderAPI.jar (optional but recommended)
   ```

2. **Install**
   ```bash
   # Stop server
   /stop
   
   # Copy to plugins folder
   cp FoliaEconomyX-2.0.0.jar /path/to/server/plugins/
   cp Vault.jar /path/to/server/plugins/
   cp PlaceholderAPI.jar /path/to/server/plugins/  # optional
   
   # Start server
   java -jar folia.jar
   ```

3. **Verify Installation**
   ```
   [INFO] [FoliaEconomyX] Enabling FoliaEconomyX v2.0.0
   [INFO] [FoliaEconomyX] YAML storage initialized successfully
   [INFO] [FoliaEconomyX] Vault hooked successfully!
   [INFO] [FoliaEconomyX] PlaceholderAPI hooked successfully!
   [INFO] [FoliaEconomyX] FoliaEconomyX v2.0.0 enabled!
   ```

---

## Configuration

### config.yml

#### Storage Settings
```yaml
storage:
  type: yaml  # Options: yaml, mysql, postgresql
  
  # Auto-save interval in seconds
  auto-save-interval: 300  # 5 minutes
  
  # Backup settings
  backups:
    enabled: true
    max-backups: 5  # Keep last 5 backups
  
  # MySQL configuration (if type: mysql)
  mysql:
    host: localhost
    port: 3306
    database: foliaeconomyx
    username: foliaeconomyx
    password: your_password_here
    pool:
      maximum-pool-size: 10
      minimum-idle: 2
```

#### Currency Configuration
```yaml
currencies:
  dollars:
    enabled: true
    name-singular: Dollar
    name-plural: Dollars
    symbol: "$"
    type: REGULAR
    starting-balance: 1000.0
    max-balance: 999999999999.0
    allow-negative: false
    allow-transfer: true
    decimal-places: 2
    
  gems:
    enabled: true
    name-singular: Gem
    name-plural: Gems
    symbol: "💎"
    type: DONATE
    starting-balance: 0.0
    require-confirmation: 3  # Triple confirmation
    confirmation-timeout: 30  # seconds
    allow-transfer: true
```

#### Performance Settings
```yaml
baltop:
  cache-duration: 300  # 5 minutes
  players-per-page: 10
  update-interval: 60  # Update every 60 seconds
  
performance:
  async-operations: true
  enable-cache: true
  cache-size: 1000
```

---

## Commands

### Player Commands

#### `/money [currency] [player]`
Check balance for one or all currencies.

**Aliases**: `/balance`, `/bal`

**Examples**:
```
/money                    → Your balance in all currencies
/money dollars            → Your balance in dollars only
/money Steve              → Steve's balance (requires permission)
/money gems Steve         → Steve's gems balance
```

**Permissions**: 
- `foliaeconomyx.money` - Check own balance
- `foliaeconomyx.money.others` - Check others' balance

---

#### `/pay <player> <amount> [currency]`
Send money to another player.

**Examples**:
```
/pay Steve 100              → Send $100 (default currency)
/pay Steve 50 gems          → Send 50 gems (requires 3 confirmations!)
```

**Donate Currency Confirmations**:
```
/pay Steve 100 gems
→ ⚠️ WARNING! You are transferring DONATE currency!
  Type command again to confirm.

/pay Steve 100 gems (2nd time)
→ ⚠️ Are you ABSOLUTELY SURE?
  Type again to confirm.

/pay Steve 100 gems (3rd time)
→ ⚠️ LAST WARNING!
  Type ONE MORE TIME to proceed.

/pay Steve 100 gems (4th time)
→ ✓ Successfully sent 💎100 to Steve
```

**Permissions**:
- `foliaeconomyx.pay` - Send regular currency
- `foliaeconomyx.pay.donate` - Send donate currency
- `foliaeconomyx.pay.bypass` - Bypass confirmations

---

#### `/baltop [currency] [page]`
View top richest players.

**Aliases**: `/balancetop`, `/topbalance`

**Examples**:
```
/baltop                   → Top 10 players (default currency)
/baltop 2                 → Page 2
/baltop gems              → Top 10 by gems
/baltop dollars 3         → Page 3 of dollars top
```

**Output**:
```
━━━━━━ Top Balances (Dollars) ━━━━━━
#1 RichPlayer - $999999.00
#2 Steve - $50000.00
#3 Alex - $25000.00
━━━━━━━━━━ Page 1/1 ━━━━━━━━━━
```

**Permissions**: `foliaeconomyx.baltop`

---

### Admin Commands

#### `/eco <give|take|set|reset>`
Admin economy management.

**Aliases**: `/economy`

**Subcommands**:

**Give Money**:
```
/eco give <player> <amount> [currency]

Examples:
/eco give Steve 5000           → Give $5000
/eco give Steve 100 gems       → Give 100 gems
```

**Take Money**:
```
/eco take <player> <amount> [currency]

Examples:
/eco take Steve 1000           → Take $1000
/eco take Steve 50 gems        → Take 50 gems
```

**Set Balance**:
```
/eco set <player> <amount> [currency]

Examples:
/eco set Steve 999999          → Set balance to $999999
/eco set Steve 0 gems          → Set gems to 0
```

**Reset to Default**:
```
/eco reset <player> [currency]

Examples:
/eco reset Steve               → Reset to starting balance
/eco reset Steve dollars       → Reset only dollars
```

**Reload Config**:
```
/eco reload                    → Reload configuration files
```

**Permissions**: `foliaeconomyx.admin`

---

## Permissions

### Default Permissions
```yaml
foliaeconomyx.*                    # All permissions (default: op)
foliaeconomyx.money                # Check own balance (default: true)
foliaeconomyx.money.others         # Check others' balance (default: op)
foliaeconomyx.pay                  # Send money (default: true)
foliaeconomyx.pay.donate           # Send donate currency (default: true)
foliaeconomyx.pay.bypass           # Bypass confirmations (default: op)
foliaeconomyx.baltop               # View baltop (default: true)
foliaeconomyx.admin                # Admin commands (default: op)
```

### Permission Groups Examples

**Default Players**:
```yaml
permissions:
  - foliaeconomyx.money
  - foliaeconomyx.pay
  - foliaeconomyx.baltop
```

**VIP Players**:
```yaml
permissions:
  - foliaeconomyx.*
  - -foliaeconomyx.admin  # All except admin
```

**Moderators**:
```yaml
permissions:
  - foliaeconomyx.money.others
  - foliaeconomyx.admin
```

---

## PlaceholderAPI

### Balance Placeholders
```
%foliaeconomyx_balance%                    → Balance in default currency
%foliaeconomyx_balance_formatted%          → Balance with symbol ($1000.00)
%foliaeconomyx_balance_<currency>%         → Balance in specific currency
%foliaeconomyx_balance_dollars_formatted%  → $1000.00
%foliaeconomyx_balance_gems_formatted%     → 💎100
```

### Top Player Placeholders
```
%foliaeconomyx_top_<position>_name%        → Top player name
%foliaeconomyx_top_<position>_balance%     → Top player balance

%foliaeconomyx_top_1_name%                 → #1 player name
%foliaeconomyx_top_1_balance%              → #1 player balance
%foliaeconomyx_top_10_name%                → #10 player name

# Specific currency
%foliaeconomyx_top_gems_1_name%            → Top 1 by gems (name)
%foliaeconomyx_top_gems_1_balance%         → Top 1 by gems (balance)
```

### Example: DecentHolograms
```yaml
lines:
  - '&6&l💰 TOP PLAYERS'
  - '&e#1 %foliaeconomyx_top_1_name% &7- &a$%foliaeconomyx_top_1_balance%'
  - '&e#2 %foliaeconomyx_top_2_name% &7- &a$%foliaeconomyx_top_2_balance%'
  - '&e#3 %foliaeconomyx_top_3_name% &7- &a$%foliaeconomyx_top_3_balance%'
```

**Auto-updates every 5 seconds!** ⚡

---

## Troubleshooting

### Plugin Not Starting

**Error**: `Storage failed to initialize!`

**Solution**:
1. Check MySQL credentials in config.yml
2. Or change `storage.type` to `yaml`
3. Plugin automatically falls back to YAML if MySQL fails

---

### Vault Not Found

**Error**: `Vault not found!`

**Solution**:
1. Download Vault: https://www.spigotmc.org/resources/vault.34315/
2. Place in plugins folder
3. Restart server

---

### Commands Show %balance%

**Solution**:
1. Delete old plugin jar
2. Delete `plugins/FoliaEconomyX/` folder
3. Install new version
4. Restart server

---

### MySQL Connection Failed

**Error**: `Access denied for user 'root'@'localhost'`

**Solutions**:

**Option 1: Use YAML** (easier)
```yaml
storage:
  type: yaml
```

**Option 2: Fix MySQL**
```sql
CREATE DATABASE foliaeconomyx;
CREATE USER 'foliaeconomyx'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON foliaeconomyx.* TO 'foliaeconomyx'@'localhost';
FLUSH PRIVILEGES;
```

Then update config.yml:
```yaml
mysql:
  username: foliaeconomyx
  password: password
```

---

### Baltop Not Updating

**Cause**: Cache update interval (default 60 seconds)

**Solution**: Wait up to 60 seconds or reload:
```
/eco reload
```

To change update speed, edit config.yml:
```yaml
baltop:
  update-interval: 30  # Update every 30 seconds
```

---

## Support

### Getting Help

1. **Check Logs**: `logs/latest.log`
2. **Config Validation**: Ensure YAML syntax is correct
3. **Version Check**: Make sure using latest version
4. **Dependencies**: Vault must be installed

### Reporting Bugs

Include:
- Server version (Folia/Paper)
- Plugin version
- Error logs
- Steps to reproduce

---

## Credits

**Author**: YourName  
**Version**: 2.0.0  
**License**: All Rights Reserved  
**Folia**: Optimized for region-based threading  

---

## Changelog

### v2.0.0
- Multi-currency support
- Donate currency triple confirmation
- MySQL + YAML storage
- Vault integration
- PlaceholderAPI support with real-time updates
- Thread-safe for Folia
- Auto-save and backups
- Baltop caching

---

**Enjoy FoliaEconomyX!** 
