**SETUP.md**
```markdown
# 🕌 Muslim Bot - Complete Setup Guide

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![Discord](https://img.shields.io/badge/Discord-Bot-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

A comprehensive Discord bot for Islamic features including prayer times, weather integration, and Islamic guidance.

## 📋 Table of Contents
- [Quick Start](#-quick-start)
- [Prerequisites](#-prerequisites)
- [Detailed Setup](#-detailed-setup)
- [Bot Configuration](#-bot-configuration)
- [Deployment](#-deployment)
- [Troubleshooting](#-troubleshooting)

## ⚡ Quick Start

### For Non-Technical Users:
1. **Invite the Bot**: [Click here to add Muslim Bot to your server](https://discord.com/oauth2/authorize?client_id=1435657169558179843)
2. **Set your region**: Use `!set-region Mecca Saudi Arabia`
3. **Start using**: Type `!help` to see all commands

### For Technical Users (Self-Hosting):
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/muslim-bot.git
cd muslim-bot

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure bot
cp .env.example .env
# Edit .env with your tokens

# 4. Run the bot
python main.py
```

## 🛠 Prerequisites

### Required:
- **Python 3.8** or higher
- **Discord Account** with server management permissions
- **Internet Connection**

### Recommended:
- **WeatherAPI Account** (free) for weather features
- **Basic terminal/command line knowledge**

## 📥 Installation Methods

### Method 1: Direct Invite (Easiest)
1. Visit: [Muslim Bot Invite Link](https://discord.com/oauth2/authorize?client_id=1435657169558179843)
2. Select your server
3. Authorize permissions
4. Start using with `!help`

### Method 2: Self-Host (Advanced)

#### Step 1: Get the Code
```bash
# Option A: Clone from GitHub
git clone https://github.com/yourusername/muslim-bot.git
cd muslim-bot

# Option B: Download ZIP
# Download from GitHub and extract
```

#### Step 2: Python Setup
```bash
# Check Python version
python --version
# Should be 3.8 or higher

# If not installed, download from python.org
```

#### Step 3: Install Dependencies
```bash
# Install required packages
pip install -r requirements.txt

# Or install individually:
pip install discord.py python-dotenv aiohttp colorama
```

#### Step 4: Bot Configuration

**Create `.env` file:**
```env
# Discord Bot Token (REQUIRED)
DISCORD_BOT_TOKEN=your_discord_bot_token_here

# WeatherAPI Key (Optional - for weather features)
WEATHER_API_KEY=your_weatherapi_key_here

# Debug Mode (Optional)
DEBUG=false
```

#### Step 5: Run the Bot
```bash
# Start the bot
python main.py

# For production (auto-restart on crash):
while true; do python main.py; sleep 1; done
```

## 🤖 Discord Bot Setup

### Creating Your Own Bot (For Self-Hosting)

#### Step 1: Create Discord Application
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **"New Application"**
3. Name it "Muslim Bot"
4. Click **"Create"**

#### Step 2: Create Bot User
1. Go to **"Bot"** section in left sidebar
2. Click **"Add Bot"**
3. Confirm by clicking **"Yes, do it!"**

#### Step 3: Configure Bot Settings
- **Username**: Muslim Bot
- **Avatar**: Upload Islamic-themed image (optional)
- **Public Bot**: ✅ Enabled
- **Require OAuth2 Code Grant**: ❌ Disabled

#### Step 4: Enable Privileged Intents
In **Bot** section, enable:
- ✅ **PRESENCE INTENT**
- ✅ **SERVER MEMBERS INTENT** 
- ✅ **MESSAGE CONTENT INTENT**

#### Step 5: Get Bot Token
1. In **Bot** section, click **"Reset Token"**
2. Copy the token
3. **IMPORTANT**: Never share this token!
4. Add to your `.env` file:
```env
DISCORD_BOT_TOKEN=your_copied_token_here
```

#### Step 6: Invite Bot to Server
Use this invite URL (replace YOUR_CLIENT_ID):
```
https://discord.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&permissions=277092774976&scope=bot%20applications.commands
```

**Required Permissions:**
- Read Messages/View Channels
- Send Messages
- Embed Links
- Attach Files
- Read Message History
- Use External Emojis

## 🌤 WeatherAPI Setup (Optional)

### Get Free API Key:
1. Visit [weatherapi.com](https://www.weatherapi.com)
2. Click **"Sign Up"** (free)
3. Verify your email
4. Get API key from dashboard
5. Add to `.env`:
```env
WEATHER_API_KEY=your_weatherapi_key_here
```

### Free Tier Limits:
- 1,000,000 calls per month
- No credit card required
- Perfect for personal use

## 🏗 Project Structure

```
muslim-bot/
├── main.py                 # Main bot file
├── .env                    # Environment variables (create this)
├── requirements.txt        # Python dependencies
├── user_regions.json       # User data (auto-created)
├── SETUP.md               # This file
└── README.md              # Project documentation
```

## ⚙️ Configuration Files

### .env File (Required)
```env
# REQUIRED: Discord Bot Token
DISCORD_BOT_TOKEN=your_bot_token_here

# OPTIONAL: WeatherAPI Key
WEATHER_API_KEY=your_weather_key_here

# OPTIONAL: Debug settings
DEBUG=false
LOG_LEVEL=INFO
```

### requirements.txt
```
discord.py>=2.3.0
python-dotenv>=1.0.0
aiohttp>=3.8.0
colorama>=0.4.6
```

## 🎯 First-Time Setup

### After Bot is Running:

1. **Test Basic Commands:**
```bash
!ping      # Check if bot responds
!info      # View bot information
!help      # See all commands
```

2. **Set Your Region:**
```bash
!set-region Mecca Saudi Arabia
# or your local city/country
```

3. **Test Features:**
```bash
!chk-weather          # Check local weather
!chk-namaz-time       # Check prayer times
!convert              # Islamic guidance
```

## 🚀 Deployment Options

### Option 1: Local Computer (Development)
```bash
# Run directly
python main.py

# Run in background (Linux/Mac)
nohup python main.py &

# Run in background (Windows)
start python main.py
```

### Option 2: Cloud Hosting (Recommended)

#### Heroku (Free Tier Available)
```bash
# Create Heroku app
heroku create your-muslim-bot

# Set environment variables
heroku config:set DISCORD_BOT_TOKEN=your_token
heroku config:set WEATHER_API_KEY=your_key

# Deploy
git push heroku main
```

#### Replit (Free)
1. Import GitHub repo to Replit
2. Add environment variables in Secrets
3. Click "Run"

#### Railway (Free Tier)
1. Connect GitHub repo
2. Add environment variables
3. Auto-deploys on push

### Option 3: VPS/Server
```bash
# Using systemd (Linux)
sudo nano /etc/systemd/system/muslim-bot.service

# Service file content:
[Unit]
Description=Muslim Bot
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/path/to/muslim-bot
ExecStart=/usr/bin/python3 main.py
Restart=always

[Install]
WantedBy=multi-user.target

# Enable and start
sudo systemctl enable muslim-bot
sudo systemctl start muslim-bot
```

## 📝 Usage Examples

### Basic Commands:
```bash
!help                    # Show all commands
!ping                    # Check bot latency
!info                    # Bot information
!test                    # Test functionality
```

### Islamic Features:
```bash
!convert                 # Learn about Islam
!set-region Dubai UAE    # Set your location
!chk-namaz-time          # Check prayer times
!chk-weather             # Local weather
```

### Region Examples:
```bash
!set-region Mecca Saudi Arabia
!set-region Medina Saudi Arabia  
!set-region Dubai UAE
!set-region London UK
!set-region New York USA
!set-region Karachi Pakistan
!set-region Jakarta Indonesia
```

## 🛠 Maintenance

### Updating the Bot:
```bash
# If using git:
git pull origin main
pip install -r requirements.txt

# Restart bot
python main.py
```

### Checking Logs:
```bash
# View real-time logs
tail -f bot.log

# Check for errors
grep "ERROR" bot.log
```

### Backup User Data:
```bash
# Backup user regions
cp user_regions.json user_regions_backup.json
```

## ❗ Troubleshooting

### Common Issues:

1. **Bot not starting:**
   - Check `.env` file exists
   - Verify token is correct
   - Check Python version

2. **Commands not working:**
   - Ensure bot has proper permissions
   - Check command prefix (`!`)
   - Verify intents are enabled

3. **Prayer times incorrect:**
   - Verify region spelling
   - Check internet connection
   - Try different city names

### Get Help:
1. Check [Troubleshooting Guide](TROUBLESHOOTING.md)
2. Create [GitHub Issue](https://github.com/yourusername/muslim-bot/issues)
3. Join support Discord server

## 🔒 Security Notes

- **Never commit** `.env` file to GitHub
- **Keep bot token** secret and secure
- **Regularly update** dependencies
- **Use environment variables** for sensitive data

## 📞 Support

- **Documentation**: [GitHub Wiki](https://github.com/yourusername/muslim-bot/wiki)
- **Issues**: [GitHub Issues](https://github.com/yourusername/muslim-bot/issues)
- **Email**: your-email@example.com

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 🎉 Congratulations!

Your Muslim Bot is now set up and ready to serve your community! 

**Next Steps:**
1. Test all commands with `!help`
2. Set your region with `!set-region`
3. Explore Islamic features
4. Share with your community

*May Allah make this bot beneficial for the Ummah* 🤲

---

**Need help?** Check our [troubleshooting guide](TROUBLESHOOTING.md) or create a GitHub issue.
```

## Additional Setup Files:

**setup.bat** (Windows Setup Script)
```batch
@echo off
echo 🕌 Muslim Bot Setup for Windows
echo ===============================

echo Checking Python...
python --version >nul 2>&1
if errorlevel 1 (
    echo ❌ Python not found! Please install Python 3.8+ from python.org
    pause
    exit /b 1
)

echo ✅ Python found

echo Installing dependencies...
pip install -r requirements.txt

if not exist ".env" (
    echo Creating .env file...
    echo # Discord Bot Configuration > .env
    echo DISCORD_BOT_TOKEN=your_bot_token_here >> .env
    echo WEATHER_API_KEY=your_weather_key_here >> .env
    echo ✅ .env template created
    echo ⚠️  Please edit .env with your actual tokens
)

echo 🎉 Setup complete!
echo Run the bot with: python main.py
pause
```

**setup.sh** (Linux/Mac Setup Script)
```bash
#!/bin/bash
echo "🕌 Muslim Bot Setup for Linux/Mac"
echo "================================"

# Check Python
if ! command -v python3 &> /dev/null; then
    echo "❌ Python3 not found! Please install Python 3.8+"
    exit 1
fi

echo "✅ Python3 found: $(python3 --version)"

# Install dependencies
echo "Installing dependencies..."
pip3 install -r requirements.txt

# Create .env if doesn't exist
if [ ! -f ".env" ]; then
    echo "Creating .env file..."
    cat > .env << EOL
# Discord Bot Configuration
DISCORD_BOT_TOKEN=your_bot_token_here
WEATHER_API_KEY=your_weather_key_here

# Optional Settings
DEBUG=false
EOL
    echo "✅ .env template created"
    echo "⚠️  Please edit .env with your actual tokens"
fi

echo "🎉 Setup complete!"
echo "Run the bot with: python3 main.py"
```

**.env.example** (Environment Template)
```env
# Discord Bot Configuration (REQUIRED)
# Get token from: https://discord.com/developers/applications
DISCORD_BOT_TOKEN=your_bot_token_here

# WeatherAPI Configuration (OPTIONAL)
# Get key from: https://www.weatherapi.com
WEATHER_API_KEY=your_weather_key_here

# Debug Settings (OPTIONAL)
DEBUG=false
LOG_LEVEL=INFO

# Bot Settings (OPTIONAL)
BOT_PREFIX=!
STATUS=Quran Recitations | !help
```

## Quick Start Commands:

**For absolute beginners:**
```bash
# 1. Download the code
git clone https://github.com/yourusername/muslim-bot.git
cd muslim-bot

# 2. Run setup script (Windows)
setup.bat

# 2. Run setup script (Linux/Mac)
chmod +x setup.sh
./setup.sh

# 3. Edit .env with your tokens
# 4. Run the bot
python main.py
```

