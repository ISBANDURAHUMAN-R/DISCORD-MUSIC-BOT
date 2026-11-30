## About the Project

<p align="center">

<img src="https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT/actions/workflows/ci.yml/badge.svg" alt="CI">   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white" alt="Python 3.12+">   <img src="https://img.shields.io/badge/discord.py-2.x-5865F2?logo=discord&logoColor=white" alt="discord.py 2.x">   <img src="https://img.shields.io/badge/Lavalink-v4-FF5722" alt="Lavalink v4">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
flowchart TD
    User["Discord\nGuild<br/>Me\nmbers"] --> Slash["Discord\nSlash<br/>Co\nmmands<br/\n>(/play,\n/queue)"]
    Slash --> Gateway["Discord\nGateway<br/>\n&\ndiscord.py"]
    Gateway --> Cogs["Music\nCogs\n&<br/>State\nVal\nidators"]
    Cogs --> Wavelink["Wavelink\n3.5<br/>Cli\nent"]
    Wavelink -->|"WebSocket IPC &<br/>Audio Stream"| Lavalink["Lavalink\nv4<br/>Java\nNode"]
    Lavalink -->|"PCM Packets"| VoiceChannel["Discord\nVoice<br/>Ch\nannel\n(UDP)"]
```

```mermaid
flowchart TD
    Start["Start\nLavalink\n&<br/>Run\npython\nbot.py"] --> Connect["Connect\nBot\nto<br/>Discord\n&\nLavalink"]
    Connect --> Cmd["User\nInvokes<br/>/pl\nay\nQuery"]
    Cmd --> Validate["Validate\nVoice\nState<br/>&\nPe\nrmissions"]
    Validate --> Resolve["Resolve\nTrack\nvia<br/>MusicSe\nrvice"]
    Resolve --> Queue["Push\nTrack\nto<br/>Guild\nQ\nueueService"]
    Queue --> Play["Stream\nAudio\n&<br/>Post\nPlayer\nEmbed"]
    Play --> Controls{"Button or<br/>Inactivity?"}
    Controls -- Button --> Update["Update\nPlayback\n/<br/>Queue\nState"]
    Controls -- Idle --> Leave["Auto-Disconnect<br/>V\n\noice Channel"]
```

```mermaid
flowchart TD
    User["Discord\nGuild<br/>Members"] --> Slash["Discord\nSlash<br/>Commands<br/\n>(/play, /queue)"]
    Slash --> Gateway["Discord\nGateway<br/>&\ndiscord.py"]
    Gateway --> Cogs["Music Cogs\n&<br/>State\nValidators"]
    Cogs --> Wavelink["Wavelink\n3.5<br/>Client"]
    Wavelink -->|"WebSocket IPC &<br/>Audio Stream"| Lavalink["Lavalink v4<br/>Java\nNode"]
    Lavalink -->|"PCM Packets"| VoiceChannel["Discord\nVoice<br/>Channel\n(UDP)"]
```

```mermaid
flowchart TD
    Start["Start Lavalink\n&<br/>Run python\nbot.py"] --> Connect["Connect Bot\nto<br/>Discord &\nLavalink"]
    Connect --> Cmd["User\nInvokes<br/>/play\nQuery"]
    Cmd --> Validate["Validate Voice\nState<br/>&\nPermissions"]
    Validate --> Resolve["Resolve Track\nvia<br/>MusicService"]
    Resolve --> Queue["Push Track\nto<br/>Guild\nQueueService"]
    Queue --> Play["Stream Audio\n&<br/>Post Player\nEmbed"]
    Play --> Controls{"Button or<br/>Inactivity?"}
    Controls -- Button --> Update["Update Playback\n/<br/>Queue State"]
    Controls -- Idle --> Leave["Auto-Disconnect<br/>V\noice Channel"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

Void Vibe is an audio streaming Discord bot built with Python, `discord.py`, and Lavalink v4. It provides independent per-server audio playback queues, interactive Discord button controls, and multi-source audio resolution across Discord voice channels. The bot features automated voice state cleanup, disconnect timers, and credential masking.

## System Architecture

```mermaid
flowchart TD
    User["Discord Guild<br/>Members"] --> Slash["Discord Slash<br/>Commands<br/>(/play, /queue)"]
    Slash --> Gateway["Discord Gateway<br/>& discord.py"]
    Gateway --> Cogs["Music Cogs &<br/>State Validators"]
    Cogs --> Wavelink["Wavelink 3.5<br/>Client"]
    Wavelink -->|"WebSocket IPC &<br/>Audio Stream"| Lavalink["Lavalink v4<br/>Java Node"]
    Lavalink -->|"PCM Packets"| VoiceChannel["Discord Voice<br/>Channel (UDP)"]
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Start["Start Lavalink &<br/>Run python bot.py"] --> Connect["Connect Bot to<br/>Discord & Lavalink"]
    Connect --> Cmd["User Invokes<br/>/play Query"]
    Cmd --> Validate["Validate Voice State<br/>& Permissions"]
    Validate --> Resolve["Resolve Track via<br/>MusicService"]
    Resolve --> Queue["Push Track to<br/>Guild QueueService"]
    Queue --> Play["Stream Audio &<br/>Post Player Embed"]
    Play --> Controls{"Button or<br/>Inactivity?"}
    Controls -- Button --> Update["Update Playback /<br/>Queue State"]
    Controls -- Idle --> Leave["Auto-Disconnect<br/>Voice Channel"]
```

## Edit .Env With Your Discord_Token And Lavalink_Password

```

## Usage

Start the Lavalink server first, then launch the bot:
```bash

## Terminal 1: Start Lavalink Server (Or Use Start-Lavalink.Bat On Windows)

java -jar Lavalink.jar

## Terminal 2: Start The Bot (Or Use Start-Bot.Bat On Windows)

python bot.py
```
Invite the bot to your Discord server with voice and slash-command permissions, join a voice channel, and use `/play` or `/queue`.

## Testing

Run the unit test suite with `pytest`:
```bash
pytest
```

## Future Improvements

- Add Docker Compose orchestration for bundling the bot and Lavalink node.
- Add persistent playlist storage per guild.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, ensure `pytest` passes, and open a pull request.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: https://github.com/ISBANDURAHUMAN-R

