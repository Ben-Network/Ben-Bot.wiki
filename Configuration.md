### **Environment Variables**
The bot uses a .env file for configuration. Below are the key variables:

| Variable         | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| `HOST`           | MySQL database host.                                                       |
| `USER`           | MySQL username.                                                           |
| `PASSWORD`       | MySQL password.                                                           |
| `DATABASE`       | MySQL database name.                                                      |
| `TABLE`          | MySQL table for storing keywords and actions.                             |
| `BOTTOKEN`       | Discord bot token.                                                        |
| `BOTID`          | Discord bot ID.                                                           |
| `OWNERID`        | Discord user ID of the bot owner.                                          |
| `BOT_MODE`       | Bot mode: `production`, `debug`, or `interactive`.                         |
| `LOG_TO_CONSOLE` | Enable/disable logging to console (`true`/`false`).                        |
| `LOG_TO_FILE`    | Enable/disable logging to a file (`true`/`false`).                         |
| `HALT_ON_ERROR`  | Halt execution on critical errors (`true`/`false`).                        |
| `LOG_FILE`       | Path to the log file.                                                     |

---

## **Usage**

### **Starting the Bot**
Run the bot using:
```bash
npm start
```

### **Modes**
The bot supports three modes:
1. **Production Mode**: Standard mode for live environments.
2. **Debug Mode**: Logs detailed information for debugging.
3. **Interactive Mode**: Allows testing commands via a terminal interface.

Set the mode in the .env file:
```env
BOT_MODE="debug"
```
