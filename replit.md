# Music Bot

## Overview
Music Bot is an advanced Discord music bot built with Python, featuring high-quality audio playback through Lavalink, modern dark-themed embeds, and extensive audio effects capabilities.

## Features
- 🎵 **High-Quality Music Playback**: Powered by Lavalink for superior audio quality
- 🎨 **Modern Dark-Themed UI**: Beautiful cyan-glowing embeds with progress bars
- 🎚️ **Advanced Audio Effects**:
  - Nightcore (speed + pitch increase)
  - 8D Audio (surround sound simulation)
  - Bass Boost (5 levels)
  - Vaporwave (slowed aesthetic)
  - Tremolo, Speed, and Pitch control
- ❤️ **Favorites System**: Save and quickly replay your favorite songs
- 📋 **Queue Management**: Full control over playback queue
- 🎵 **Playlist Management**: Create, manage, and share custom playlists
- 🔁 **Loop Modes**: Track loop, queue loop, or disabled
- 🔀 **Shuffle**: Randomize queue order
- 🔊 **Volume Control**: 0-200% volume range
- 🔁 **Autoplay**: Automatically play similar songs when queue ends
- 🔒 **24/7 Mode**: Keep bot in voice channel continuously
- 🎨 **Music Recommendations**: Get AI-assisted music suggestions

## Project Structure
```
├── app.py                 # Main entry point (Flask + Discord bot)
├── bot.py                 # Discord bot class with Dark Music branding
├── cogs/
│   ├── music.py          # Music playback commands
│   ├── effects.py        # Audio effects (nightcore, 8D, bassboost, etc.)
│   ├── favorites.py      # Favorites system
│   ├── playlist.py       # Playlist management
│   ├── advanced.py       # Advanced features (autoplay, 24/7 mode, recommendations)
│   └── player.py         # Interactive player UI
├── data/
│   ├── favorites.json    # User favorites storage
│   ├── playlists.json    # User playlists storage
│   └── server_settings.json # Server-specific settings
└── utils/                # Helper utilities
```

## Commands

### Music Playback
- `/play <query>` - Play a song or playlist
- `/search <query>` - Search and choose from results
- `/pause` - Pause current song
- `/resume` - Resume playback
- `/skip` - Skip current song
- `/stop` - Stop and clear queue
- `/disconnect` - Leave voice channel

### Queue Management
- `/queue` - View current queue
- `/nowplaying` - Show current song details
- `/shuffle` - Shuffle the queue
- `/loop <mode>` - Set loop mode (track/queue/off)
- `/seek <seconds>` - Jump to position
- `/volume <0-200>` - Adjust volume

### Audio Effects
- `/nightcore` - Enable nightcore effect
- `/8d` - Enable 8D audio effect
- `/bassboost <level>` - Boost bass (1-5)
- `/vaporwave` - Enable vaporwave effect
- `/tremolo` - Enable tremolo effect
- `/speed <multiplier>` - Change playback speed
- `/pitch <multiplier>` - Change pitch
- `/cleareffects` - Remove all effects

### Favorites
- `/addfavorite` - Add current song to favorites
- `/favorites` - View your favorites list
- `/playfavorite <index>` - Play a favorite song
- `/playallfavorites` - Add all favorites to queue
- `/removefavorite <index>` - Remove from favorites

### Playlist Management
- `/playlist_create <name>` - Create a new playlist
- `/playlist_delete <name>` - Delete a playlist
- `/playlist_list` - List all your playlists
- `/playlist_info <name>` - Get detailed info about a playlist
- `/playlist_addqueue <name>` - Add current queue to a playlist
- `/playlist_load <name>` - Load and play a playlist
- `/playlist_remove <name> <index>` - Remove a song from a playlist
- `/playlist_rename <old_name> <new_name>` - Rename a playlist

### Advanced Features
- `/setup [channel]` - Set up AI chat channel for music recommendations
- `/ping` - Test bot performance and latency (with detailed metrics)
- `/ai [query]` - AI Music Assistant - Get smart music recommendations
- `/autoplay` - Toggle autoplay similar songs when queue ends
- `/enable247` - Enable 24/7 mode (bot stays in voice channel)
- `/disable247` - Disable 24/7 mode

## Setup Instructions

### 1. Discord Bot Token
1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application
3. Go to "Bot" section and create a bot
4. Copy the bot token
5. Add `DISCORD_TOKEN` to Replit Secrets

### 2. Lavalink Server
You need a Lavalink server for audio processing. Options:

**Option A: Use Public Lavalink Server**
- Add these to Secrets:
  - `LAVALINK_HOST`: lavalink server host
  - `LAVALINK_PORT`: server port
  - `LAVALINK_PASSWORD`: server password

**Option B: Host Your Own**
- Run Lavalink in a separate server
- Configure with your server details

### 3. Bot Permissions
Invite the bot with these permissions:
- Read Messages/View Channels
- Send Messages
- Embed Links
- Connect to Voice
- Speak

## Recent Changes
- **2025-10-19 v2.2**: Major UI overhaul and AI improvements
  - **NEW**: `/setup` command to configure AI chat channel
  - **NEW**: Enhanced `/ping` with CPU, memory, uptime, and detailed performance metrics
  - **RENAMED**: `/art` → `/ai` - Better name for AI music assistant
  - **ENHANCED**: Completely redesigned embeds with better colors and formatting
  - **ENHANCED**: AI assistant now supports 8+ music categories (workout, study, party, sad, sleep, rock, pop, hip hop)
  - **ENHANCED**: Smarter recommendations based on mood and activity
  - **IMPROVED**: Beautiful gradient colors and professional UI design
  
- **2025-10-19 v2.1.1**: Improved AI assistant and performance monitoring
  - **NEW**: `/ping` command shows bot latency and connection status
  - **ENHANCED**: `/art` AI music assistant with smart recommendations
  - **ENHANCED**: AI assistant responds to workout, study, party, sad, sleep music requests
  - **CHANGED**: Bot name updated to "Music Bot" for simplicity
  
- **2025-10-19 v2.1**: Added comprehensive playlist and advanced features
  - **NEW**: Complete playlist management system (create, delete, load, manage)
  - **NEW**: Autoplay feature - automatically plays similar songs when queue ends
  - **NEW**: 24/7 mode - keep bot in voice channel continuously
  - **NEW**: Music recommendations assistant (`/art` command)
  - **NEW**: Playlist commands support creating, managing, and sharing playlists
  - **ENHANCED**: Server-specific settings persistence
  
- **2025-10-19 v2.0.1**: GUI player complete with real-time updates
  - **FIXED**: Real-time GUI updates - player panel now updates for ALL events:
    - Button clicks (play/pause, skip, stop, shuffle, loop, volume)
    - Track starts (auto-updates when new song begins)
    - Track ends (auto-updates when queue empties)
    - Idle state (shows "Player Idle" when no music playing)
  - **FIXED**: Idle state handling - proper UI when playback stops
  - **FIXED**: GUI lifecycle - panel stays in sync throughout entire playback cycle
  
- **2025-10-19 v2.0**: Enhanced Dark Music bot with unified GUI player
  - **NEW**: Unified `/music` command with interactive button controls
  - **NEW**: 24/7 operation - bot stays in VC without auto-disconnect
  - **NEW**: Large album artwork display in player panel
  - **NEW**: 8 interactive buttons (⏮️ ⏯️ ⏹️ ⏭️ 🔀 🔁 🔊 🔉)
  - Implemented all core music commands
  - Added 8 audio effects (nightcore, 8D, bassboost, etc.)
  - Implemented favorites system with persistence
  - Dark-themed embeds with cyan accent color (#00d9ff)
  - Fixed app.py entry point for container hosting

## Configuration
All configuration is managed through environment variables (Replit Secrets):
- `DISCORD_TOKEN`: Your Discord bot token
- `LAVALINK_HOST`: Lavalink server hostname
- `LAVALINK_PORT`: Lavalink server port
- `LAVALINK_PASSWORD`: Lavalink server password

## Next Phase Features (Future)
- Multi-bot architecture for simultaneous voice channels
- Unified control panel for managing multiple bot instances
- Advanced lossless audio format support
- Playlist import/export functionality
- Persistent listening history database
- Auto-DJ mode with recommendations

## Notes
- Bot requires Lavalink server to function
- Uses wavelink 3.4.1 for Lavalink integration
- Favorites are stored in `data/favorites.json`
- Playlists are stored in `data/playlists.json`
- Server settings (autoplay, 24/7 mode) stored in `data/server_settings.json`
- Keep-alive Flask server runs on port 5000
