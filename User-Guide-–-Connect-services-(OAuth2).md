# 🔗 User Guide – Connect services (OAuth2)

Connecting a service allows **AREA to act on your behalf**.  
For example, you can connect **GitHub**, **Google Calendar**, or other providers so AREA can read events, monitor changes, or trigger actions.

This process uses a secure and standard authentication flow called **OAuth2**.

---

## 🔐 What is OAuth2? (Simple explanation)

OAuth2 is a **secure way to grant access without sharing your password**.

Here’s how it works:
1. AREA redirects you to the service provider (Google, GitHub, etc.).
2. You log in **directly on the provider’s website**.
3. You approve the requested permissions.
4. You are redirected back to AREA.

📌 AREA never sees or stores your password.

---

## 🖥️ Connect a service (Web)

1. Open the **Services** page.
2. Click **Connect a service**.
3. Search for the service you want (for example **GitHub** or **Google**).
4. Click **Connect**.
5. A new window opens:
   - Log in to the provider if required.
6. Review the requested permissions and click **Allow**.
7. You are redirected back to AREA.
8. The service now appears as **Connected**.

✅ The service is ready to be used in your AREA automations.

---

## 📱 Connect a service (Mobile)

1. Open the **Services** tab in the app.
2. Select the service you want to connect.
3. A browser window opens for the provider login.
4. Approve the requested permissions.
5. The app automatically returns to the Services screen.
6. The service status updates to **Connected**.

📌 Mobile and web connections use the same account and permissions.

---

## 🌐 If the connection window does not open

If nothing happens when you try to connect a service:

- Check if your browser is **blocking pop-ups**
- Try again or use a **different browser**
- On mobile, ensure the app is **allowed to open external links**

💡 Ad blockers or strict privacy settings can also prevent the window from opening.

---

## 📊 What data is shared

When you connect a service:

- You only grant **the permissions you explicitly approve**
- AREA stores a **secure access token**, not your password
- You can revoke access **at any time** from the provider’s own account settings

📌 AREA cannot access anything beyond the approved scope.

---

## 🔌 Disconnecting a service

To disconnect a service:

- Use the **Disconnect** option if it is available
- The service will no longer be usable in AREA automations

⚠️ In some builds:
- Disconnecting only updates the UI
- To fully remove access, revoke the permission directly from the provider (Google, GitHub, etc.) or contact support

---

## 📜 Common permission requests

Examples of typical permissions:

- **Calendar services**
  - Read events
  - Create or update events

- **GitHub**
  - Read profile information
  - Manage repositories or webhooks

- **Other providers**
  - Similar scoped permissions based on the service features

📌 If you are unsure, ask your administrator which permissions are required for your use case.

---

If you encounter issues while connecting a service, refer to the FAQ or contact your administrator.
