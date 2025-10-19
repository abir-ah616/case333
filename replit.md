# Free Fire Bot Project

## Overview
This is a Python-based automation bot for the Garena Free Fire game. The bot can interact with the game's servers, handle authentication, send messages, and perform various in-game actions.

## Project Structure
- `main.py` - Main entry point for the bot, handles authentication and game interactions
- `xC4.py` - Core utilities for encryption, packet creation, and protocol buffer handling
- `Pb2/` - Directory containing Protocol Buffer definitions for game communication
- `requirements.txt` - Python package dependencies

## Server Configuration

### Bangladesh (BD) Server
The bot is currently configured to connect to the **Bangladesh (BD) server**:
- **GetLoginData URL**: `https://clientbp.common.ggbluefox.com/GetLoginData`
- **MajorLogin URL**: `https://loginbp.ggblueshark.com/MajorLogin`
- **Host headers**: Configured for `loginbp.common.ggbluefox.com` and `clientbp.common.ggbluefox.com`

### Switching to India Server (if needed)
To switch to India server, update these URLs in `main.py`:
- **GetLoginData URL**: Change to `https://client.ind.freefiremobile.com/GetLoginData`
- **Host header**: Update to match the India server

## Setup & Configuration

### Dependencies
All required Python packages are listed in `requirements.txt` and are automatically installed:
- requests - HTTP client
- aiohttp - Async HTTP client
- pycryptodome - Encryption library
- protobuf-decoder - Protocol buffer decoder
- python-cfonts - Console fonts/styling
- psutil, pyjwt, pytz - Various utilities

### Running the Bot
The bot runs as a console application via the "Bot" workflow. It attempts to:
1. Authenticate with Garena servers using credentials
2. Establish TCP connections for online and chat functionality  
3. Process incoming game packets and respond to commands
4. Handle squad invites, chat messages, and emote actions

### Important Notes
- The bot uses hardcoded credentials in `main.py` (line 448) that need to be updated for actual use
- Make sure your credentials match the configured server (BD/India)
- This is a console-only application (no web interface)

## Recent Changes
- 2025-10-17: Initial project import and setup in Replit environment
- 2025-10-17: **Integrated Bangladesh (BD) server support**
  - Updated GetLoginData URL to BD server endpoint
  - Configured proper Host headers for BD server
  - Bot successfully connects to BD server
- Added Python 3.12 support
- Configured dependencies and workflow
- Created .gitignore for Python project
