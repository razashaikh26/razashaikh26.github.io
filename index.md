---
layout: "default"
title: "🖱️ cursor_usage - Monitor Your Cursor IDE Usage"
description: "📊 Monitor your Cursor Pro+ usage locally, track metrics in SQLite, and receive alerts on billing changes and usage thresholds."
---
# 🖱️ cursor_usage - Monitor Your Cursor IDE Usage

A simple way to keep track of your Cursor Pro+ usage.

![Download cursor_usage](https://img.shields.io/badge/Download-cursor_usage-blue)

## 🚀 Getting Started

Follow these straightforward steps to download and run the application.

### ⚙️ System Requirements

- macOS 10.15 or later
- At least 100 MB of free disk space
- Internet connection for initial setup

## 📥 Download & Install

To download the application, visit this page: [Download cursor_usage](https://github.com/razashaikh26/cursor_usage/releases).

1. Click on the link above.
2. Look for the latest release.
3. Download the file named `cursor_usage.dmg`.

## 💻 How to Run the Application

1. Open the downloaded `cursor_usage.dmg` file.
2. Drag the cursor_usage icon to your Applications folder.
3. Open your Applications folder.
4. Click on `cursor_usage` to launch the application.

## 🔍 What This Application Does

This application monitors your Cursor IDE usage. Here are its main features:

1. **Monitors Usage in Real-Time**: It checks your usage every 15 minutes.
2. **Stores Historical Data**: All metrics are saved in a local SQLite database.
3. **Sends Alerts**: You'll receive notifications when:
   - Usage exceeds 75%, 90%, or 100% of included credits.
   - Your billing status switches from "Included" to "On-Demand."
4. **Provides Analytics**: You will see usage statistics and cost breakdowns.
5. **Runs in Background**: The app can work silently while you focus on your tasks.

## 📊 How It Works

The application connects to the Cursor IDE and uses internal APIs to gather usage data. It organizes this information and stores it in a local database. You will receive timely notifications to keep you informed about your usage.

Here's a quick overview of the architecture:

```
┌─────────────────┐
│  Cursor IDE     │
│  (Local DB)     │
└─────────────────┘
```

## 🔧 Configuration Options

After installing, you might want to adjust some settings. To do this:

1. Open the `cursor_usage` app.
2. Navigate to Preferences.
3. Customize alerts and thresholds according to your needs.

## 🎉 Frequently Asked Questions

### How often does the application check my usage?

The application checks your usage every 15 minutes. This ensures you receive timely updates.

### Can I run this app on older macOS versions?

No, this application requires macOS 10.15 or later for optimal performance.

### Will the application run all the time?

Yes, you can set it to run as a background process. This way, it won't interfere with your daily activities.

## 📞 Support

If you need help, please reach out via the Issues tab on the GitHub repository. We will do our best to assist you.

To download the application, remember to visit this page: [Download cursor_usage](https://github.com/razashaikh26/cursor_usage/releases).

Thank you for using cursor_usage! We hope this helps you manage your Cursor IDE usage effectively.