# nodejsSetup
# 🟢 Installing Node.js on Ubuntu

This guide explains how to **install Node.js** on Ubuntu using the **official Node.js website** and **nvm (Node Version Manager)** — the recommended method for flexibility and stability.

---

## 📸 Screenshot – Node.js Download Page
Here’s the official **Node.js Download Page** you’ll visit:

![Node.js Download Page](assests/download.png)

---

## 🌐 Step 1: Visit the Official Node.js Website

1. Open your browser and go to 👉 [https://nodejs.org](https://nodejs.org)  
2. On the top navigation bar, click on **“Download”**.  
3. You’ll see an option to select:
   - **Version:** Choose the **LTS (Long Term Support)** version → it’s **more stable and bug-free**.  
   - **Platform:** Select **Linux** (for Ubuntu users).  
   - **Installation Type:** Choose **nvm** (Node Version Manager) under “using”.  
   - **Package Manager:** Choose **npm**.  

> ⚠️ The “Current” version is for developers who want the latest features — but it’s not recommended for most users since it may have bugs.

---

## 🧰 Step 2: Run the command given in the text box 

![Node.js Download Page](assests/commands.png)

NVM helps you install and manage multiple Node.js versions easily.

Run these commands in your Ubuntu terminal:

### 1.Download and install nvm:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```
### 2.In lieu of restarting the shell
```bash
\. "$HOME/.nvm/nvm.sh"
```
### 3.Download and install Node.js:
```bash
nvm install 22
```
### 4.Verify the Node.js version:

```bash
node -v # Should print "v22.20.0".
```
### 5.Verify npm version:
```bash
npm -v # Should print "10.9.3".
```