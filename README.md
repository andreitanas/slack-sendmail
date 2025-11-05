# Slack Sendmail

A drop-in replacement for `sendmail` that sends system notifications to Slack using webhooks instead of email.

## Features

- Compatible with standard `sendmail` command-line interface
- Parses email format (headers and body)
- Sends formatted messages to Slack with nice block formatting
- Configurable via environment variable or config file
- Handles multipart emails and extracts plain text
- No external dependencies (uses Python standard library only)

## Installation

### 1. Get a Slack Webhook URL

1. Go to [Slack Incoming Webhooks](https://api.slack.com/messaging/webhooks)
2. Create a new webhook for your workspace and channel
3. Copy the webhook URL (looks like: `https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXX`)

### 2. Install the Script

```bash
# Copy the script to a system location
sudo cp slack-sendmail /usr/local/bin/
sudo chmod +x /usr/local/bin/slack-sendmail

# Optional: Create symlink to replace sendmail
# (Backup original sendmail first!)
# sudo mv /usr/sbin/sendmail /usr/sbin/sendmail.orig
# sudo ln -s /usr/local/bin/slack-sendmail /usr/sbin/sendmail
```

### 3. Configure Webhook URL

Choose one of these configuration methods:

#### Option A: Environment Variable

```bash
export SLACK_WEBHOOK_URL='https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
```

Add to `/etc/environment` for system-wide configuration:
```bash
echo 'SLACK_WEBHOOK_URL="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"' | sudo tee -a /etc/environment
```

#### Option B: Config File

Create a config file in one of these locations:

**User-specific:**
```bash
mkdir -p ~/.config/slack-sendmail
cp config.example ~/.config/slack-sendmail/config
# Edit the file and add your webhook URL
```

**System-wide:**
```bash
sudo mkdir -p /etc/slack-sendmail
sudo cp config.example /etc/slack-sendmail/config
sudo chmod 600 /etc/slack-sendmail/config
# Edit the file and add your webhook URL
```

## Usage

### Basic Usage

```bash
# Send a simple message
echo "Test message body" | slack-sendmail user@example.com

# Send with subject
cat <<EOF | slack-sendmail user@example.com
Subject: Test Subject
From: system@localhost
To: admin@example.com

This is the message body.
EOF
```

### Sendmail-Compatible Flags

```bash
# Extract recipients from email headers
echo "To: admin@example.com
Subject: Test

Body" | slack-sendmail -t

# Set sender (accepted but ignored, for compatibility)
echo "Test" | slack-sendmail -f sender@example.com recipient@example.com

# Ignore dots (accepted but ignored, for compatibility)
echo "Test" | slack-sendmail -i recipient@example.com
```

### System Integration Examples

Many system utilities use sendmail. Here are some examples:

**Cron jobs:**
```bash
# Cron will use sendmail to send job output
# Add this to crontab:
MAILTO=admin@example.com
0 2 * * * /path/to/backup-script.sh
```

**System monitoring:**
```bash
# Tools like logwatch, fail2ban, etc. can use sendmail
# They will automatically send notifications to Slack
```

**Custom scripts:**
```bash
#!/bin/bash
# Your backup script
if ! /path/to/backup.sh; then
    echo "Backup failed at $(date)" | sendmail -s "Backup Failure" admin@example.com
fi
```

## Testing

Test your configuration:

```bash
cat <<EOF | ./slack-sendmail admin@example.com
Subject: Test Notification
From: system@$(hostname)
To: admin@example.com

This is a test notification from slack-sendmail.

Hostname: $(hostname)
Date: $(date)
Status: All systems operational
EOF
```

You should see a nicely formatted message in your Slack channel!

## Message Format

Messages are sent to Slack using Block Kit formatting:
- Subject appears as a header
- From and To fields are shown side-by-side
- Body is formatted as a code block (monospace)
- Long messages are truncated at 2900 characters

## Troubleshooting

### No webhook URL configured

If you see:
```
Error: No Slack webhook URL configured.
```

Make sure you've set `SLACK_WEBHOOK_URL` environment variable or created a config file.

### Permission denied

Make sure the script is executable:
```bash
chmod +x /usr/local/bin/slack-sendmail
```

### HTTP errors

If you get HTTP errors, verify:
- Your webhook URL is correct
- Your Slack workspace hasn't revoked the webhook
- You have network connectivity

## Requirements

- Python 3.6 or later
- No external dependencies (uses only Python standard library)

## License

MIT License - feel free to use and modify as needed.
