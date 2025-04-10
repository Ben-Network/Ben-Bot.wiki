### **Common Issues**

1. **Bot Not Responding**:
   - Ensure the bot token is correct in the `.env` file.
   - Check if the bot is online in Discord.
   - Verify that the bot has the necessary permissions in the Discord server.

2. **Database Errors**:
   - Verify MySQL credentials in the `.env` file.
   - Ensure the database and table exist.
   - Check if the MySQL server is running and accessible.
   - Use the MySQL command-line client or a GUI tool to test the connection.

3. **Cache Issues**:
   - Run `/drop-cache` to clear and update the cache.
   - Check if the `cache.json` file exists and is not corrupted.
   - Ensure the bot has write permissions for the cache directory.

4. **Invalid JSON in Database**:
   - Use a JSON validator to check and fix the `action` field in the database.
   - Ensure all JSON objects are properly formatted and escaped.

5. **Command Not Found**:
   - Verify that the command is correctly defined in the `commands` directory.
   - Check the bot logs for errors during command registration.

6. **Bot Crashes on Startup**:
   - Check the `.env` file for missing or invalid values.
   - Run the bot in `debug` mode (`BOT_MODE="debug"`) to get detailed error logs.
   - Ensure all dependencies are installed using `npm install`.

### **Debugging Tips**
- Use the `debug` mode by setting `BOT_MODE="debug"` in the `.env` file.
- Check the logs for detailed error messages.
- Use tools like `mysql` or `phpMyAdmin` to inspect the database.
