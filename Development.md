### **Folder Structure**
- commands: Slash command definitions.
- events: Event handlers for Discord events.
- modes: Mode-specific behavior.
- scripts: Utility scripts and helpers.

### **Adding a Command**
1. Create a new file in the commands folder.
2. Define the command using the `SlashCommandBuilder`.
3. Export the command object.

Example:
```js
const { SlashCommandBuilder } = require('discord.js');

module.exports = {
    data: new SlashCommandBuilder()
        .setName('example')
        .setDescription('An example command.'),
    async execute(interaction) {
        await interaction.reply('This is an example command!');
    },
};
```
