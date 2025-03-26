# 📚 SmartDash - Frequently Asked Questions (FAQ)

---

## 🔹 What is SmartDash?

SmartDash is a lightweight web application that provides a clean, responsive interface for **monitoring smart devices**, **visualizing solar and environmental data**, and **managing user preferences** — all in one place. It’s designed for simplicity, customization, and real-time updates.

---

## 🔹 What kind of devices can I manage?

SmartDash supports a variety of smart devices:
- 💡 **Light**
- 🔌 **Plug**
- 🌡 **Thermostat**
- 🌪 **Fan**
- 📡 **Sensor**
- ☀️ **Fronius** (solar panel systems)

---

## 🔹 How can I add a new device?

On the homepage:
1. Fill in the **Device Name**
2. Enter the **Device IP**
3. Select the **Device Type**
4. Click **“Add Device”**

---

## 🔹 How do I delete a device?

Right-click (or long-press on mobile) on a device card to open the context menu, then click **"Delete"**.

---

## 🔹 How does the solar panel data section work?

When a device of type `fronius` is added, SmartDash fetches real-time solar data:
- ⚡ **Power Output**
- 🔋 **Energy Produced / Consumed**
- 🔁 **Grid Import / Export**
- 🔌 **Voltage & Current per Phase**
- 🌱 **CO₂ Savings**

Data is updated live and displayed through dynamic charts.

---

## 🔹 Can I view environmental data?

Yes! If a **thermostat** or **sensor** is added, SmartDash will show:
- 🌡 **Temperature**
- 💧 **Humidity**
- 🌬 **Air Pressure**

This data updates automatically every second.

---

## 🔹 How do I change the theme or hide IP addresses?

Go to `Settings → Appearance` to:
- Switch between **Dark** and **Light** mode
- Toggle **IP address visibility** on/off

---

## 🔹 What happens when I click a device?

Clicking a device:
- **Toggles its state** (`on/off`) for lights, fans, plugs, etc.
- Opens specific dashboards for devices like **Fronius** (solar) and **Thermostat** (temperature)

---

## 🔐 User Accounts

---

### 🔹 How do I create an account?

Click on **Register**, choose a username and password. After registering, log in to access your personal dashboard.

---

### 🔹 Is my data private?

Yes. User data (devices & settings) is stored separately and securely. Passwords are hashed using `bcrypt`, and session control is managed via Flask-Login.

---

### 🔹 Can I reset my password?

Not yet. Password reset is currently not supported. If needed, please contact support for help.

---

### 🔹 How do I log out?

Go to `Settings → Account` and click the **Logout** button to safely exit your session.

---

## 📬 Support

---

### 🔹 Where can I get help?

You can:
- Use the **"Contact Support"** button inside the app  
- Submit an issue on the [GitHub Issues page](https://github.com/t0ry003/SmartDash/issues)

---

