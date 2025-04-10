### **Prerequisites**
1. **Node.js**: Ensure you have Node.js (v16 or higher) installed. Download it from [nodejs.org](https://nodejs.org/).
2. **MySQL**: A MySQL database is required for storing keywords and actions. Install it from [mysql.com](https://www.mysql.com/).
   - **Optional**: Install **phpMyAdmin** for easier database management.
      - Follow this guide for installing MySQL and phpMyAdmin on Ubuntu: [How To Install and Secure phpMyAdmin on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu).
      - **Important**: Avoid using phpMyAdmin instances provided by cPanel or other web-hosted platforms, as they may lack required extensions for full functionality.
3. **Discord Bot**: Create a bot on the [Discord Developer Portal](https://discord.com/developers/applications).

### **Steps**
1. Clone the repository:
   ```bash
   git clone https://github.com/Ben-Network/Ben-Bot.git
   cd ben-bot
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Configure the `.env` file:
   - Rename `.env.example` to `.env`.
   - Update the values with your database credentials, bot token, and other configurations.

4. Set up the MySQL database:
   - Create a database and table using the following SQL:
     ```sql
     CREATE DATABASE BenDB;
     USE BenDB;
     CREATE TABLE keywords (
         id INT AUTO_INCREMENT PRIMARY KEY,
         word VARCHAR(255) NOT NULL,
         action JSON NOT NULL,
         authorID VARCHAR(255),
         notes TEXT,
         activations INT DEFAULT 0
     );
     ```

5. Start the bot:
   ```bash
   npm start
   ```

6. Invite the bot:
Generate an invite link [here](https://kindkid27.github.io/Join-Bot-Invite-Generator/#521875611201).   
Follow the instructions [here](https://github.com/brockbreacher/Join-Bot-Invite-Generator/blob/main/README.md#instructions) on how to get your bot's user ID.   
This is a tool created by [brockbreacher](https://github.com/brockbreacher) on GitHub, here is his [repo](https://github.com/brockbreacher/Join-Bot-Invite-Generator), here is my [modified version](https://github.com/kindkid27/Join-Bot-Invite-Generator/).   
I've created a PR on his repo, and if it's accepted I will edit this to go to his link instead.

### **Testing the Setup**
- Use the `/create` command to add a keyword.
- Test the bot by sending a message containing the keyword.
