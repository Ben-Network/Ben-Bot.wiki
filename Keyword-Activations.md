### **How It Works**
The bot listens for messages and checks for keyword activations. Each keyword is associated with an action, which can be:
- **Text**: Sends a text response.
- **Local File**: Sends a file from the server.
- **Web File**: Sends a file from a URL.

### **Adding a Keyword**
Use the `/create` command:
```bash
/create keyword="hello" actiontype="txt" actioncontent="Hello, world!"
```

### **Updating a Keyword**
Use the `/update` command:
```bash
/update keyword="hello" actiontype="txt" actioncontent="Hi there!"
```

### **Deleting a Keyword**
Use the `/delete` command:
```bash
/delete keyword="hello"
```
