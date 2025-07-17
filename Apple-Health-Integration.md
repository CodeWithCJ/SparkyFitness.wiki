## 📲 Create a Shortcut

Use the link below to create the iOS Shortcut:

**[Create Shortcut](https://www.icloud.com/shortcuts/fae06d6495014d44a0938f14072b0b83)**

---

## 🔧 Configure Server URL and API Key

1. Update the Shortcut with your server URL and API key. You can generate the API key from the app’s **Settings** menu.

```
URL: https://your-domain.com/api/health-data
API Key: MyAPIKey123123123123123123123123123
```

2. To generate an API key:
   - Go to the **Settings** screen.
   - Make sure you have configured an **encryption key** and passed it as an environment variable.
   - Refer to the provided `.env.example` file for guidance.

> ⚠️ You must set the encryption key before generating the API key.

---

## 🔐 Authorization Format

Use the following format in your request header:

```
Bearer Your_APIKey
```

✅ **Example:**

```
Bearer MyAPIKey123123123123123123123123123
```

> ⚠️ Make sure there is a **space** between `Bearer` and the API key. Without it, the request will fail.


![image](https://github.com/user-attachments/assets/894b0c88-b4ac-42a4-a046-6d910dcd39ca)
