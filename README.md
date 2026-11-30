## About the Project

<p align="center">

<img src="https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT/actions/workflows/ci.yml/badge.svg" alt="CI">   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white" alt="Python 3.12+">   <img src="https://img.shields.io/badge/discord.py-2.x-5865F2?logo=discord&logoColor=white" alt="discord.py 2.x">   <img src="https://img.shields.io/badge/Lavalink-v4-FF5722" alt="Lavalink v4">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
DISCORD-MUSIC-BOT/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── cogs/
│   ├── __init__.py
│   ├── music.py
│   └── player_controls.py
├── services/
│   ├── __init__.py
│   ├── music_service.py
│   └── queue_service.py
├── tests/
│   ├── __init__.py
│   ├── test_music_service.py
│   ├── test_queue.py
│   └── test_validators.py
├── utils/
│   ├── __init__.py
│   ├── embeds.py
│   └── validators.py
├── .env.example
├── .gitignore
├── application.yml
├── bot.py
├── config.py
├── LICENSE
├── README.md
├── requirements.txt
├── start-bot.bat
└── start-lavalink.bat
```
```

❖ Key Features

- Lavalink v4 architecture powered by Wavelink 3.5 with WebSocket audio encoding.
- 14 native Discord application slash commands with parameter auto-completion and validation.
- Interactive Discord UI button controls attached directly to player embeds.
- Isolated per-guild queuing supporting single-track and whole-queue loop modes.
- Automated voice channel departure on inactivity or listener abandonment.
- Automated unit test suite covering queue pagination, loop math, and provider fallback logic.

➵ Quick Start

1. Ensure Python 3.12+ and Java Runtime Environment (JRE 17 or 21) are installed, and obtain `Lavalink.jar` (Lavalink v4.x).
2. Clone the repository and install dependencies:
```bash
git clone https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT.git
cd DISCORD-MUSIC-BOT
python -m pip install -r requirements.txt
```
3. Configure environment variables:
```bash
cp .env.example .env

⬢ Technologies Used

- **Language & Runtime:** Python 3.12+, Java 21 LTS (for Lavalink)
- **Bot Framework & Audio:** `discord.py` 2.x, Wavelink 3.5, Lavalink v4
- **Testing:** `pytest`
- **Configuration:** `.env`, `application.yml`

➴ System Architecture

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

1. Ensure Python 3.12+ and Java Runtime Environment (JRE 17 or 21) are installed, and obtain `Lavalink.jar` (Lavalink v4.x).
2. Clone the repository and install dependencies:
```bash
git clone https://github.com/ISBANDURAHUMAN-R/DISCORD-MUSIC-BOT.git
cd DISCORD-MUSIC-BOT
python -m pip install -r requirements.txt
```
3. Configure environment variables:
```bash
cp .env.example .env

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

