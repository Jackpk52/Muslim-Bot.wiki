# Troubleshooting Wiki - Muslim Bot

**README.md** (Add this to your project root)
```markdown
# 🕌 Muslim Bot - Troubleshooting Guide

![Discord](https://img.shields.io/badge/Discord-7289DA?style=for-the-flat&logo=discord&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-flat&logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## 🚨 Common Issues & Solutions

### 🤖 Bot Not Starting

**Issue:** Bot fails to start or crashes immediately

**Solutions:**
1. **Check Token Configuration**
   ```bash
   # Verify .env file exists and has correct format
   cat .env
   ```
   Should contain:
   ```env
   DISCORD_BOT_TOKEN=your_actual_bot_token_here
   WEATHER_API_KEY=your_weatherapi_key_optional
   ```

2. **Python Version Check**
   ```bash
   python --version
   # Requires Python 3.8 or higher
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **File Structure Verification**
   ```
   Muslim-Bot/
   ├── main.py
   ├── .env
   ├── requirements.txt
   ├── user_regions.json (auto-created)
   └── README.md
   ```

### 🛑 Bot Online But Commands Not Working

**Issue:** Bot shows online but commands don't respond

**Solutions:**
1. **Check Bot Permissions**
   - Ensure bot has these permissions in your server:
     - ✅ Read Messages/View Channels
     - ✅ Send Messages
     - ✅ Embed Links
     - ✅ Use Slash Commands

2. **Verify Command Prefix**
   - All commands use `!` prefix
   - Example: `!help`, `!ping`

3. **Check Intents**
   - Enable these intents in Discord Developer Portal:
     - ✅ PRESENCE INTENT
     - ✅ SERVER MEMBERS INTENT
     - ✅ MESSAGE CONTENT INTENT

### 🕋 Prayer Times Not Accurate

**Issue:** Prayer times are incorrect or not showing

**Solutions:**
1. **Verify Region Setting**
   ```bash
   !set-region Mecca Saudi Arabia
   ```
   - Use proper city names (e.g., "Mecca" not "Makkah")
   - Include country for ambiguous cities

2. **Check API Status**
   - Prayer times use Aladhan API (free)
   - Visit: [Aladhan API Status](http://api.aladhan.com)

3. **Calculation Method**
   - Default: Muslim World League (method 4)
   - To change, modify `DEFAULT_METHOD` in code

### 🌤️ Weather Command Not Working

**Issue:** `!chk-weather` returns errors

**Solutions:**
1. **WeatherAPI Key**
   - Get free API key from [weatherapi.com](https://www.weatherapi.com)
   - Add to `.env` file:
     ```env
     WEATHER_API_KEY=your_key_here
     ```

2. **Region Verification**
   - Ensure region is set first: `!set-region City Country`
   - Use internationally recognized city names

3. **API Limits**
   - Free tier: 1,000,000 calls/month
   - Check usage at WeatherAPI dashboard

### 💾 Data Not Saving

**Issue:** User regions or settings not persisting

**Solutions:**
1. **File Permissions**
   ```bash
   # Ensure write permissions
   chmod 644 user_regions.json
   ```

2. **Check File Location**
   - `user_regions.json` should be in project root
   - File is auto-created on first use

3. **JSON Format**
   - If corrupted, delete `user_regions.json`
   - File will be recreated automatically

### 🔧 Installation Issues

**Python Package Installation Fails:**

```bash
# Try these alternatives:
pip install -r requirements.txt
# or
python -m pip install -r requirements.txt
# or
pip3 install -r requirements.txt
```

**Specific Package Issues:**
```bash
# If discord.py fails:
pip install discord.py==2.3.0

# If colorama fails:
pip install colorama --user
```

### 📱 Mobile App Issues

**Issue:** Bot behaves differently on mobile

**Solutions:**
1. **Discord Mobile Limitations**
   - Some embeds may display differently
   - Commands work the same as desktop

2. **Network Issues**
   - Check mobile internet connection
   - Try switching between WiFi and mobile data

## 🐛 Debug Mode

Enable debug logging by adding this to your `.env` file:

```env
DEBUG=true
LOG_LEVEL=DEBUG
```

View detailed logs in terminal when running the bot.

## 📋 Command Reference

| Command | Usage | Description |
|---------|-------|-------------|
| `!help` | `!help` | Show all commands |
| `!ping` | `!ping` | Check bot latency |
| `!info` | `!info` | Bot information |
| `!convert` | `!convert` | Shahada guide |
| `!set-region` | `!set-region City Country` | Set location |
| `!chk-weather` | `!chk-weather` | Weather check |
| `!chk-namaz-time` | `!chk-namaz-time` | Prayer times |

## 🚀 Quick Fix Script

Create `fix_bot.py` for common issues:

```python
#!/usr/bin/env python3
"""
Muslim Bot Quick Fix Script
Run this to fix common issues
"""

import os
import sys
import subprocess

def run_fixes():
    print("🔄 Running Muslim Bot fixes...")
    
    # Check Python version
    python_version = sys.version_info
    if python_version < (3, 8):
        print("❌ Python 3.8+ required")
        return False
    
    print("✅ Python version OK")
    
    # Check requirements
    try:
        subprocess.check_call([sys.executable, "-m", "pip", "install", "-r", "requirements.txt"])
        print("✅ Dependencies installed")
    except:
        print("❌ Failed to install dependencies")
        return False
    
    # Check .env file
    if not os.path.exists('.env'):
        print("⚠️  Creating .env template...")
        with open('.env', 'w') as f:
            f.write('DISCORD_BOT_TOKEN=your_token_here\n')
            f.write('WEATHER_API_KEY=your_weather_key_here\n')
        print("✅ .env template created")
    
    print("🎯 All fixes completed!")
    return True

if __name__ == "__main__":
    run_fixes()
```

## 🔍 Error Messages & Solutions

| Error Message | Solution |
|---------------|----------|
| `Command not found` | Check command prefix (`!`) |
| `Missing permissions` | Re-invite bot with proper permissions |
| `API rate limited` | Wait and try again later |
| `Invalid region` | Use proper city/country format |
| `Weather service unavailable` | Check WeatherAPI key |
| `Prayer times unavailable` | Check internet connection |

## 📞 Support

### Before Asking for Help:
1. ✅ Check this troubleshooting guide
2. ✅ Verify your `.env` file configuration
3. ✅ Check bot permissions in Discord
4. ✅ Try the `!ping` command to test basic functionality

### Create an Issue:
When creating a GitHub issue, include:
- Error messages from console
- Steps to reproduce the issue
- Your Python version
- Operating System

## 🎯 Performance Tips

1. **Keep Bot Updated**
   - Regularly pull latest changes
   - Update dependencies monthly

2. **Monitor API Usage**
   - WeatherAPI: 1M calls/month free
   - Aladhan API: Unlimited free use

3. **Server Resources**
   - Minimal RAM required (50MB)
   - No database needed (uses JSON files)

---

**Need more help?** Check our [GitHub Issues](https://github.com/yourusername/muslim-bot/issues) or create a new issue!

*May Allah make this bot beneficial for the Ummah* 🤲
```

## Additional Wiki Pages:

Create these files in your GitHub repo:

**.github/ISSUE_TEMPLATE/bug-report.md**
```markdown
---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''

---

## Bug Description
<!-- Clear description of the bug -->

## Steps to Reproduce
1. 
2. 
3. 

## Expected Behavior
<!-- What should happen -->

## Actual Behavior
<!-- What actually happens -->

## Screenshots/Logs
<!-- If applicable -->

## Environment
- Python Version:
- OS: 
- Bot Version:

## Additional Context
<!-- Any other information -->
```

**.github/ISSUE_TEMPLATE/feature-request.md**
```markdown
---
name: Feature Request
about: Suggest an idea for this project
title: '[FEATURE] '
labels: enhancement
assignees: ''

---

## Feature Description
<!-- Clear description of the feature -->

## Why is this needed?
<!-- Explain the benefit -->

## Implementation Ideas
<!-- How could this be implemented? -->

## Additional Context
<!-- Any other information -->
```

**CONTRIBUTING.md**
```markdown
# Contributing to Muslim Bot

## How to Contribute
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Code Style
- Use meaningful variable names
- Add comments for complex logic
- Follow PEP 8 guidelines

## Areas Needing Help
- Additional Islamic features
- More region support
- Improved error handling
- Documentation
```
