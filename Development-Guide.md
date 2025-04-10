Welcome to the development guide for `ben-bot`. This page provides an in-depth look at the features, utilities, and best practices for contributing to and extending the bot. Use this as your go-to reference for understanding the codebase and implementing new features.

---

## **Table of Contents**
1. Project Structure
2. Features Overview
3. Logging System
4. Database Operations
5. Cache Management
6. Command Development
7. Event Handling
8. Bot Modes
9. Environment Variables
10. Best Practices

---

## **Project Structure**

The project is organized into the following key directories:

- **commands**: Contains all slash commands for the bot.
- **events**: Event handlers for Discord events (e.g., `messageCreate`).
- **modes**: Mode-specific behavior (e.g., production, debug, interactive).
- **resources**: Contains utility scripts for logging, database operations, cache management, etc.
  - **scripts**: Includes tools for logging, database operations, and cache management.
  - **cache**: Stores cache files and analytics.

---

## **Features Overview**

### **Core Features**
- **Keyword Activations**: Responds to specific keywords with text, local files, or web files.
- **Slash Commands**: User and admin commands for managing bot behavior.
- **Cache System**: Optimized caching for database queries.
- **Logging**: Custom logging system for debugging and monitoring.
- **Bot Modes**: Configurable modes (`production`, `debug`, `interactive`).

---

## **Logging System**

The logging system is implemented in `#file:logger.js`. It supports logging to both the console and a file, with configurable log levels.

### **Usage**
To use the logger, import it into your file:
```javascript
const { log, info, warn, error, critical, success } = require('../resources/scripts/logger');
```

### **Log Levels**
- **INFO**: General information.
- **WARN**: Warnings about potential issues.
- **ERROR**: Errors that need attention.
- **CRITICAL**: Critical errors that may halt execution.
- **SUCCESS**: Positive outcomes or successful operations.

### **Examples**
```javascript
info('This is an informational message.');
warn('This is a warning message.');
error('This is an error message.');
critical('This is a critical error.');
success('This operation was successful!');
```

### **Configuration**
Logging behavior is controlled via `.env`:
```properties
LOG_TO_CONSOLE="true"
LOG_TO_FILE="false"
LOG_FILE="bot.log"
```

---

## **Database Operations**

The database operations are centralized in `#file:database-operation.js`. This script handles CRUD operations for the MySQL database and integrates with the cache system.

### **Supported Operations**
- **Add**: Add a new keyword activation.
- **Remove**: Delete an existing keyword activation.
- **Modify**: Update an existing keyword activation.
- **Read**: Retrieve data from the cache or database.

### **Usage**
To perform a database operation, use the `operation` function:
```javascript
const { operation } = require('../resources/scripts/database-operation');

// Example: Add a new keyword
await operation('add', 'hello', { type: 'txt', content: 'Hello, world!' }, '123456789', 'Optional notes');
```

### **Error Handling**
Errors are logged with detailed information, including the function name, file name, and variables.

---

## **Cache Management**

The cache system is implemented in `#file:cache-management.js`. It improves performance by reducing database queries.

### **Key Functions**
- **`monitorCache`**: Watches the cache file for changes and creates backups.
- **`createCacheBackup`**: Creates a timestamped backup of the cache.
- **`truncateOldBackups`**: Deletes old backups to maintain a size limit.
- **`restoreCacheBackup`**: Restores the cache from a backup.
- **`trackCacheUsage`**: Tracks cache hits and misses for analytics.

### **Usage**
Import the cache management functions:
```javascript
const { monitorCache, createCacheBackup, restoreCacheBackup } = require('../resources/scripts/MYSQL_cache/cache-management');

// Example: Start monitoring the cache
monitorCache();
```

### **Configuration**
Cache settings are defined in `#file:cache-config.js`:
```javascript
module.exports = {
    cacheFilePath: 'resources/cache/cache.json',
    cacheBackupsPath: 'resources/cache/cache-backups',
    maxBackupSizeMB: 10,
};
```

---

## **Command Development**

Commands are stored in the `commands` directory. Each command is a module that exports a `SlashCommandBuilder` object and an `execute` function.

### **Structure**
```javascript
const { SlashCommandBuilder } = require('discord.js');

module.exports = {
    type: 'user', // or 'admin'
    data: new SlashCommandBuilder()
        .setName('command-name')
        .setDescription('Command description'),
    async execute(interaction) {
        // Command logic here
    },
};
```

### **Adding a Command**
1. Create a new file in the `commands` directory.
2. Define the command using the structure above.
3. The bot will automatically load and deploy the command.

---

## **Event Handling**

Event handlers are stored in the `events` directory. Each event module exports a `name` and an `execute` function.

### **Structure**
```javascript
module.exports = {
    name: 'eventName',
    async execute(...args) {
        // Event logic here
    },
};
```

### **Adding an Event**
1. Create a new file in the `events` directory.
2. Define the event using the structure above.
3. The bot will automatically register the event.

---

## **Bot Modes**

The bot supports three modes, configured via the `BOT_MODE` environment variable:
- **Production**: Standard mode for live environments.
- **Debug**: Logs detailed information for debugging.
- **Interactive**: Allows testing commands via a terminal interface.

### **Mode Configuration**
Modes are managed in `#file:modeConfig.js`. Each mode has specific behavior:
- **Production**: Minimal logging.
- **Debug**: Verbose logging and replay functionality.
- **Interactive**: Simulates user interactions in the terminal.

---

## **Environment Variables**

The bot uses a `.env` file for configuration. Below are the key variables:

| Variable         | Description                                                                 |
|-------------------|----------------------------------------------------------------------------|
| `HOST`           | MySQL database host.                                                        |
| `USER`           | MySQL username.                                                             |
| `PASSWORD`       | MySQL password.                                                             |
| `DATABASE`       | MySQL database name.                                                        |
| `TABLE`          | MySQL table for storing keywords and actions.                               |
| `BOTTOKEN`       | Discord bot token.                                                          |
| `BOTID`          | Discord bot ID.                                                             |
| `OWNERID`        | Discord user ID of the bot owner.                                           |
| `BOT_MODE`       | Bot mode: `production`, `debug`, or `interactive`.                          |
| `LOG_TO_CONSOLE` | Enable/disable logging to console (`true`/`false`).                         |
| `LOG_TO_FILE`    | Enable/disable logging to a file (`true`/`false`).                          |

---

## **Best Practices**

1. **Use the Logger**: Always use the logging system for consistent and detailed logs.
   - An exception to this is when you want it to look pretty, and it's really useful to have throughout all the modes, such as the startup messages. In those cases, you'd use chalk.
2. **Validate Inputs**: Ensure all inputs are validated to prevent errors.
3. **Follow the Structure**: Adhere to the project structure for commands, events, and scripts.
4. **Test in Debug Mode**: Use `BOT_MODE="debug"` for testing new features.
5. **Document Your Code**: Add comments and update the Wiki for any new features.

---