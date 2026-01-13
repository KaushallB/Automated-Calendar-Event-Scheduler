# Automated Calendar Event Scheduler

## Overview
Automated Calendar Event Scheduler is an intelligent workflow built with n8n that streamlines the process of scheduling events in Google Calendar. It leverages AI to interpret natural language chat messages, extract event details, check for calendar availability, and automatically create events, all in the Asia/Kathmandu timezone.

## Screenshot
![Workflow Screenshot](ss.png)

## Features
- **AI-Powered Event Parsing:** Uses a custom AI agent to parse user chat messages and extract event details (start time, end time, summary, description) in strict JSON format.
- **Google Calendar Integration:** Automatically checks for event conflicts and creates new events in your Google Calendar.
- **Timezone Support:** All scheduling is handled in Asia/Kathmandu (UTC +05:45) timezone.
- **Chat-Based Workflow:** Users interact via chat; the system responds with confirmations or prompts for alternative time slots if conflicts are detected.
- **Memory Buffer:** Maintains conversational context for improved scheduling accuracy.

## Workflow Explanation
1. **Chat Trigger:** The workflow starts when a chat message is received.
2. **AI Agent:** The message is processed by an AI agent, which extracts event details in JSON format.
3. **Event Parsing:** A JavaScript code node parses the AI output.
4. **Availability Check:** The workflow queries Google Calendar for existing events in the requested time slot.
5. **Conditional Logic:** If a conflict is found, the user is prompted to choose another time. If the slot is free, the event is created.
6. **Event Creation:** The event is added to Google Calendar with all relevant details.

## Technologies Used
- **n8n**: Workflow automation platform
- **LangChain**: AI agent and memory management
- **Google Calendar API**: Event management
- **JavaScript**: Data parsing and logic

## Setup Instructions
1. Clone this repository.
2. Import the `Calendar Scheduler.json` workflow into your n8n instance.
3. Configure your Google Calendar credentials in n8n.
4. Ensure your n8n timezone is set to Asia/Kathmandu.
5. Start the workflow and interact via the chat interface.
