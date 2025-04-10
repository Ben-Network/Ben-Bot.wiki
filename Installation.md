### **Prerequisites**
1. **Node.js**: Ensure you have Node.js (v16 or higher) installed. Download it from [nodejs.org](https://nodejs.org/).
2. **MySQL**: A MySQL database is required for storing keywords and actions. Install it from [mysql.com](https://www.mysql.com/).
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

### **Testing the Setup**
- Use the `/create` command to add a keyword.
- Test the bot by sending a message containing the keyword.
