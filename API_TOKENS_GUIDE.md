# API Tokens Configuration Guide

This guide explains how to configure API tokens for the bug tracker service.

## Required Tokens

### Slack Bot Token
- **Format**: `xoxb-YOUR-SLACK-BOT-TOKEN-HERE`
- **Scope**: `channels:history`, `channels:read`, `chat:write`
- **How to get**: Create a Slack app and install it to your workspace

### Zendesk API Token  
- **Format**: Your Zendesk API token
- **Scope**: Read access to tickets
- **How to get**: Generate from Zendesk Admin > API settings

### Shortcut API Token
- **Format**: Your Shortcut API token  
- **Scope**: Read access to stories
- **How to get**: Generate from Shortcut Account Settings > API Tokens

## Environment Configuration

Add these tokens to your environment file:

```yaml
slackBotToken: "YOUR_SLACK_BOT_TOKEN_HERE"
zendeskApiToken: "YOUR_ZENDESK_API_TOKEN_HERE"  
shortcutApiToken: "YOUR_SHORTCUT_API_TOKEN_HERE"
```

## Security Notes

- Never commit actual tokens to git
- Use environment variables or AWS Secrets Manager in production
- Rotate tokens regularly
- Limit token scopes to minimum required permissions
