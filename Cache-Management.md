### **Overview**
The bot uses a cache to improve performance by reducing database queries. The cache is stored in cache.json.

### **Commands**
- `/drop-cache`: Clears and updates the cache.
- `/read`: Reads data from the cache or database.

### **Cache Backup**
The bot automatically creates backups of the cache in cache-backups.
> Please note that the `monitorCache` module is not used, so automatic backups are not used.
> This feature will probably be removed, same as a few others to reduce project size and complexity.