# 🚀 RSS Feed – Daily AI Tech News Automation with n8n

An automated AI-powered news aggregation workflow built using **n8n** that collects the latest technology and AI news from RSS feeds, filters duplicate articles, organizes the latest updates, and delivers a daily news digest directly to your inbox.

## 📌 Project Overview

Keeping up with the latest developments in Artificial Intelligence and Technology can be time-consuming.

This project automates the entire process using n8n. It fetches news articles from RSS feeds, removes duplicate entries, sorts articles by publication date, selects the top 3 latest articles, and formats them into an easy-to-read daily news digest.

## ✨ Features

- 🔄 **Automated RSS Fetching** – Collects news from RSS feeds automatically.
- 🤖 **AI & Tech News Updates** – Keeps you informed about the latest developments.
- 🧹 **Duplicate Removal** – Prevents repeated news articles using their URLs.
- 📅 **Date Sorting** – Sorts articles from newest to oldest.
- 📰 **Top 3 News Selection** – Selects the three latest articles.
- 📧 **Email Notifications** – Delivers formatted news updates through email.
- ⚡ **Workflow Automation** – Reduces manual effort using n8n.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| RSS Feed | News collection |
| JavaScript | Data processing and filtering |
| Email | News delivery |
| Docker | Local n8n hosting (optional) |

## 🔄 Workflow Architecture

The automation follows this process:

1. **Schedule Trigger** – Runs the workflow automatically at a scheduled time.
2. **RSS Feed Read** – Fetches the latest AI and technology news.
3. **Code Node** – Processes incoming articles.
4. **Remove Duplicates** – Filters duplicate articles using their URLs.
5. **Sort Articles** – Arranges articles by publication date.
6. **Select Top 3** – Picks the three newest articles.
7. **Format News** – Generates a clean HTML email containing the selected articles.
8. **Send Email** – Delivers the daily news digest.

## 🧩 JavaScript Processing

The Code Node handles:

- Extracting RSS articles.
- Removing duplicate URLs.
- Sorting articles by publication date.
- Selecting the latest three articles.
- Preparing formatted news content.

Example:

```javascript
const articles = $input.all().map(item => item.json);

// Remove duplicate articles using their URL
const unique = [
  ...new Map(
    articles
      .filter(a => a.link && a.title)
      .map(a => [a.link, a])
  ).values()
];

// Sort newest first
unique.sort((a, b) => {
  return new Date(b.isoDate || b.pubDate || 0) -
         new Date(a.isoDate || a.pubDate || 0);
});

// Select top 3 articles
const top3 = unique.slice(0, 3);

return top3.map(article => ({
  json: article
}));
```

## ⚙️ Requirements

Before running this project, make sure you have:

- n8n (self-hosted or cloud)
- An active RSS feed URL
- An email account connected to n8n
- Basic knowledge of n8n workflows

## 🚀 Installation & Setup

### Step 1: Install n8n

You can use n8n Cloud or run n8n locally using Docker.

### Step 2: Create a Workflow

1. Open your n8n instance.
2. Create a new workflow.
3. Add a Schedule Trigger node.
4. Configure the RSS Feed Read node with your preferred AI and
