# 📘 User Guide – Example Use Cases

This page provides **real-world examples** of how to use AREA automations.  
The exact actions and reactions available depend on which services are enabled in your environment.

Use these examples as inspiration to build your own automations.

---

## 📅 Example 1: GitHub activity → Google Calendar

### 🎯 Goal  
Automatically create a calendar event when activity occurs on a GitHub repository.

### Steps
1. Connect **GitHub** and **Google Calendar**.
2. Go to the **AREA** page and create a new AREA.
3. **Action**
   - Service: **GitHub**
   - Action type: *Webhook / Repository event*
   - Select the repository and event types.
4. **Reaction**
   - Service: **Google Calendar**
   - Action type: *Create Event*
5. Fill in the event details:
   - Title
   - Start time
   - End time
6. Create the AREA.

📌 Useful to track releases, issues, or important repository activity.

---

## ▶️ Example 2: YouTube new video reminder

### 🎯 Goal  
Create a calendar reminder whenever a YouTube channel publishes a new video.

### Steps
1. Connect **YouTube** and **Google Calendar**.
2. Create a new AREA.
3. **Action**
   - Service: **YouTube**
   - Action type: *New Video*
   - Select the channel.
4. **Reaction**
   - Service: **Google Calendar**
   - Action type: *Create Event*
5. Use the video title as the event summary.
6. Create the AREA.

📌 Ideal for following content creators or official channels.

---

## ⏱️ Example 3: Time delay → Calendar event

### 🎯 Goal  
Create a calendar event after a specific delay.

### Steps
1. Connect **Google Calendar**.
2. Create a new AREA.
3. **Action**
   - Service: **Timer**
   - Action type: *Delay Action*
   - Set the delay (in seconds).
4. **Reaction**
   - Service: **Google Calendar**
   - Action type: *Create Event*
5. Create the AREA.

📌 Useful for reminders, follow-ups, or delayed notifications.

---

## 🌐 Example 4: Custom webhook → Calendar event (Advanced)

### 🎯 Goal  
Trigger a calendar event from an **external system** (CI tool, script, monitoring service, etc.).

### Steps
1. Connect **Google Calendar**.
2. Create a new AREA.
3. **Action**
   - Service: **Custom Webhook**
4. AREA generates a **webhook URL**.
5. Configure your external tool to send data to this URL.
6. When data is received, the calendar event is created automatically.

⚠️ This use case is intended for advanced users or administrators.

---

## 💡 Tips for building good use cases

- Start simple: **one action + one reaction**
- If a service does not appear, it may **not be enabled** in your environment
- Use **clear titles and timestamps** so events are easy to find later
- Test each AREA individually before creating more complex workflows

---

If you need help adapting one of these examples, contact your administrator or support team.
