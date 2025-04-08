### **Overview**
The bot uses a custom logger (`logger.js`) for logging messages. Logs can be written to the console or a file.

### **Log Levels**
- `INFO`: General information.
- `WARN`: Warnings.
- `ERROR`: Errors.
- `CRITICAL`: Critical errors.

### **Configuration**
Enable/disable logging in the .env file:
```env
LOG_TO_CONSOLE="true"
LOG_TO_FILE="false"
```
