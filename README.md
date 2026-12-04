KINICH RPG --- Discord Webhook Builder
A browser-based Discord webhook builder for creating, previewing, and sending Discord messages with rich embeds.
Live website: https://kinich-rpg.github.io/DiscordWebhookMessageBuilder/
Features
Send a normal Discord message or a rich embed.
Live Discord-style preview while editing.
Edit the webhook display name and avatar URL.
Automatically look up a webhook's name and avatar when Discord allows the browser request.
Embed title, description, title URL, and color customization.
Add, duplicate, and remove embed fields (up to 25 fields per embed).
Choose whether each field is displayed inline.
Character counters for message content, title, description, and field inputs.
Optional author, author icon, thumbnail, main image, footer, and footer icon.
Optional timestamp using the current UTC time or a custom date and time.
Generate and copy the message JSON.
Reset the builder to its default state.
Includes a ready-to-edit example in the Description box.
Getting started
Open the Webhook Builder.
Paste your Discord webhook URL into Discord Webhook URL.
Optionally edit the webhook name and avatar.
Edit the message content and embed details. The Description box starts with an example that you can customize or replace.
Check the Live Preview.
Select Send to Discord to send the message, or Copy JSON to copy the generated payload.
Deploy with GitHub Pages
This project is a static website and can be hosted with GitHub Pages.
Open the repository: Kinich-RPG/kinich-discord-webhook-builder.
Upload index.html to the repository's root folder.
Open Settings → Pages.
Under Build and deployment, choose Deploy from a branch.
Select the main branch and the /(root) folder, then select Save.
Wait for GitHub Pages to finish deploying.
Open the website URL shown in the GitHub Pages settings.
Security notice
This version sends requests directly from the visitor's browser. The webhook URL is entered in the page and can be exposed to anyone who can inspect the browser or page activity. Do not publish or share a webhook URL.
For a public website, use a secure backend or serverless function to keep webhook credentials private, validate requests, and apply rate limits. Do not put webhook tokens or other secrets in the HTML, JavaScript, or a public GitHub repository.
Browser or network restrictions may also prevent direct requests to Discord. If sending or automatic webhook profile lookup fails, the browser may be blocking the request; this standalone version does not include a server-side proxy.
Discord embed limits
The builder includes character counters and a maximum of 25 fields for an embed. Discord may reject a message if it exceeds Discord's API limits or contains invalid data.
Project files
kinich-discord-webhook-builder/
└── index.html
Credits
Created and maintained by KINICH RPG.
GitHub: https://github.com/Kinich-RPG
Repository: https://kinich-rpg.github.io/DiscordWebhookMessageBuilder/
