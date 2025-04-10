### **Overview**
The bot uses a custom logger (`logger.js`) for logging messages. Logs can be written to the console or a file, depending on the configuration.

### **Log Levels**
- `INFO`: General information about bot operations.
- `WARN`: Warnings about potential issues that do not stop execution.
- `ERROR`: Errors that require attention but do not halt the bot.
- `CRITICAL`: Critical errors that may halt execution.
- `SUCCESS`: Positive outcomes or successful operations.

### **Example Log Outputs**
```plaintext
[INFO] Bot started successfully.
[WARN] Missing optional configuration: LOG_FILE.
[ERROR] Database connection failed: Access denied for user 'root'.
[CRITICAL] Unhandled exception in command handler.
[SUCCESS] Keyword "hello" added successfully.
```

### **Configuration**
Enable/disable logging in the `.env` file:
```env
LOG_TO_CONSOLE="true"
LOG_TO_FILE="false"
LOG_FILE="bot.log"
```

### **Best Practices**
- Use `INFO` for routine operations.
- Use `WARN` for recoverable issues.
- Use `ERROR` for significant problems.
- Use `CRITICAL` for issues that require immediate attention.
