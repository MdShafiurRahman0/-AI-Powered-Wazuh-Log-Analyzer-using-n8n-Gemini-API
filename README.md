
# AI-Powered Wazuh Log Analyzer using n8n & Gemini API

## 📌 Overview
This project demonstrates an intelligent Security Operations (SOC) automation workflow. It uses **n8n** to fetch security logs from **Wazuh** and analyzes them using Google's **Gemini API**. Users can interact with the n8n Chat interface (e.g., asking "Give me the top 10 logs"), and the system will dynamically fetch, analyze, and return a beautifully formatted, human-readable summary of the security events.

## 🚀 Prerequisites
To replicate this project, you need:
* **n8n** installed and running (Docker or Cloud).
* **Wazuh Manager / Wazuh Indexer** running with accessible API credentials.
* A **Google Gemini API Key** (from Google AI Studio).

---

## 🛠️ Step-by-Step Implementation Guide

### Step 1: Initialize the n8n Chat Interface
We start by setting up the entry point for user interaction.
1. Open your n8n workspace and create a new workflow.
2. Add a **Chat Trigger** node. This allows you to type prompts directly into the n8n UI.
3. Keep the default settings. The user's input will be accessible via `{{ $json.chatInput }}`.

### Step 2: Configure the Wazuh API Connection (Fetch Logs)
Next, we need to retrieve logs based on the user's request.
1. Add an **HTTP Request** node and connect it after the Chat Trigger.
2. Set the **Method** to `GET` (or `POST` if querying the OpenSearch/Indexer directly).
3. Set the **URL** to your Wazuh API endpoint (e.g., `https://YOUR_WAZUH_IP:55000/security/user/authenticate` or your specific alerts index).
4. Under **Authentication**, select `Basic Auth` or `Header Auth` and enter your Wazuh API credentials.
5. (Optional) Add query parameters to limit the log count (e.g., `limit: 10`) so you don't overload the LLM.

### Step 3: Integrate Google Gemini API for Analysis
Now, we pass the retrieved logs and the user's prompt to Gemini for intelligent analysis.
1. Add the **Google Gemini** node (or an HTTP Request node configured for the Gemini API) after the Wazuh node.
2. Set up your **Credentials** by pasting your Gemini API Key.
3. Select the **Resource** as `Chat` or `Text Generation` and choose a model (e.g., `gemini-1.5-flash` or `gemini-pro`).
4. In the **Prompt/Message** field, dynamically map the data using n8n expressions. Create a structured prompt like this:

   ```text
   User Request: {{ $('Chat Trigger').item.json.chatInput }}
   
   Here are the latest Wazuh Security Logs: 
   {{ $json.body.data.items }}
   
   Please analyze these logs based on the user's request. Summarize the findings, highlight any critical threats, and format the output cleanly using bullet points.
   ```

### Step 4: Return the Analyzed Output to Chat
Finally, format the response so the user can read it in the chat interface.
1. Ensure the Gemini node's output is directly linked to the end of the workflow.
2. If using n8n's built-in AI Agent/Chat UI features, map the generated text from Gemini back to the Chat output response.
3. Save the workflow and click **Test Workflow**.
4. Open the **Chat** panel at the bottom of the n8n interface, type "Give me top 10 logs", and watch the AI analyze your Wazuh environment in real-time!

---

## 👨‍💻 Author
**Md. Shafiur Rahman**
* GitHub: [@MdShafiurRahman0](https://github.com/MdShafiurRahman0)
* Email: shafiur.rahman.shadat@gmail.com
```
