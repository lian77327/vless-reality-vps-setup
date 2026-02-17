# vless-reality-vps-setup
A detailed guide to setting up your own VPN on a VPS server.

# 🚀 Cheat Sheet: Setting Up a Personal VPN with VLESS + XTLS-Reality

Recently, classic protocols like WireGuard and OpenVPN are increasingly being blocked by Deep Packet Inspection (DPI) systems. In these notes, I've gathered the essentials for migrating to the **Xray (VLESS + XTLS-Reality)** stack.

This setup masks your traffic to look like regular HTTPS visits to popular, trusted websites (e.g., microsoft.com or apple.com), making it practically invisible to DPI filtering.

## 🛠️ Choosing a VPS: What to Look For

Not just any random server will work perfectly for the Reality protocol. When selecting a hosting provider, focus on a few key parameters:
* **Location & IP Type:** A standard European or US server is usually fine. However, finding a VPS with a **Residential IP** (especially in the US) is a massive advantage if you want to bypass strict geographical blocks on streaming services.
* **Specs:** For personal use, a basic tier (1 vCPU, 512 MB — 1 GB RAM) is more than enough.
* **Virtualization:** Stick to KVM (OpenVZ can cause kernel issues when running certain routing scripts).

## ⚙️ Installation & Configuration (The Main Guide)

Configuring the Xray core manually via JSON files can be tedious, especially if you are doing it from scratch. Fortunately, there are convenient bash scripts (like 3x-ui) that deploy a user-friendly web control panel.

To avoid duplicating walls of terminal commands and panel screenshots here, I highly recommend following this [comprehensive guide to setting up VLESS + Reality](https://toproxylab.com/blog/vless-reality-setup). It covers the entire process step-by-step: from choosing the right VPS provider to generating your keys and finally launching the connection on your iPhone.

## 📱 Client Apps

Once the server side is up and running, you'll need a client app that supports VLESS and Reality protocols.

* **For iOS (iPhone / iPad):**
  * *FoXray* — A great, lightweight, and free client.
  * *V2Ray Tun* or *Shadowrocket* (paid, but the most feature-rich option).
* **For Android:**
  * *v2rayNG* — The classic choice, supports all modern protocols.
  * *NekoBox* — Offers a more advanced interface and routing rules.
* **For PC (Windows / macOS):**
  * *v2rayN* or *NekoRay*.

**How to connect:**
In the 3x-ui panel, after creating a new user, you'll get a specific link starting with `vless://...`. The easiest way to connect on mobile is to simply scan the generated QR code directly from your computer screen.

---
*These notes are updated periodically as new versions of Xray-core are released.*
