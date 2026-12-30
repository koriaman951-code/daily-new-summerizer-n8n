# Daily News Summarizer (n8n + OpenRouter + Google Sheets)

An automated **n8n** workflow that collects daily news from multiple RSS feeds, generates a 3-line summary and 3 category tags for each article using **OpenRouter**, and appends the structured results to **Google Sheets**.

## How It Works

1. **Schedule Trigger** – Runs daily at **7:00 AM**.
2. **RSS Feed Read (Parallel)** – Fetches articles from two news feeds simultaneously.
3. **Merge** – Combines both RSS feed outputs into a single list of articles.
4. **Loop Over Items (Split In Batches)** – Processes articles one at a time (`Batch Size: 1`).
5. **HTTP Request (OpenRouter)** – Sends each article's title and description to `https://openrouter.ai/api/v1/chat/completions` using `openrouter/free` (with `JSON.stringify` escaping) to return a 3-line summary and 3 category tags in JSON format.
6. **Google Sheets** – Appends each record to the `new summarizer` sheet with the columns:
   - `Date`
   - `Headline`
   - `Source URL`
   - `Summary`
   - `Tags`

## Setup Instructions

1. **Import the Workflow**
   - Open your n8n instance and import the workflow JSON file.
2. **Configure RSS Feeds**
   - Update the URLs in both **RSS Feed Read** nodes with your preferred news sources.
3. **Add OpenRouter API Key**
   - Create a free API key at [openrouter.ai/keys](https://openrouter.ai/keys).
   - In the **HTTP Request** node, under **Headers → Using Fields Below**, set:
     - `Authorization`: `Bearer YOUR_OPENROUTER_API_KEY`
     - `Content-Type`: `application/json`
4. **Connect Google Sheets**
   - Create a Google Sheet with Row 1 headers: `Date`, `Headline`, `Source URL`, `Summary`, `Tags`.
   - Connect your Google Sheets credentials in the **Append row in sheet** node and select your document and sheet tab.
5. **Set Timezone & Activate**
   - Open **Workflow Settings** and set your timezone (e.g., `Asia/Kolkata`) so the 7:00 AM schedule matches your local time.
   - Toggle the workflow to **Active**.

## Tech Stack

- **n8n** (self-hosted workflow automation)
- **OpenRouter API** (`openrouter/free`)
- **RSS Feeds**
- **Google Sheets**
