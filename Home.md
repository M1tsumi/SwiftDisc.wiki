# SwiftDisc

**SwiftDisc** is a modern, cross-platform Discord API library built natively in Swift for creating Discord bots and applications. It provides a production-ready solution with full support for Discord API v10, emphasizing Swift concurrency, type safety, and clean architecture.

## Overview

SwiftDisc is designed from the ground up to leverage Swift's modern features including async/await, structured concurrency, and strong typing. The library draws architectural inspiration from discord.py while implementing patterns idiomatically for the Swift ecosystem.

### Key Features

- **🚀 Swift Concurrency First** — Built entirely on async/await and AsyncSequence for scalable, responsive applications
- **🎯 Strongly Typed** — Comprehensive type-safe models that match Discord's API payloads exactly
- **🌐 Cross-Platform** — Runs seamlessly on iOS, macOS, tvOS, watchOS, and Windows
- **🏗️ Clean Architecture** — Clear separation between REST, Gateway, Models, and Client layers
- **⚡ Production Ready** — Respects Discord rate limits and connection lifecycles out of the box
- **Zero Dependencies** — No external dependencies required

## Platform Support

| Platform | Minimum Version |
|----------|----------------|
| iOS | 14.0+ |
| macOS | 11.0+ |
| tvOS | 14.0+ |
| watchOS | 7.0+ |
| Windows | Swift 5.9+ |

> **Note:** WebSocket support on non-Apple platforms may vary across Swift Foundation implementations. SwiftDisc uses conditional compilation and abstraction layers to maintain Windows compatibility.

## Installation

SwiftDisc is distributed via Swift Package Manager. Add it to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/M1tsumi/SwiftDisc.git", from: "0.7.0")
]
```

Then add it to your target dependencies:

```swift
targets: [
    .target(
        name: "YourBot",
        dependencies: ["SwiftDisc"]
    )
]
```

## Quick Start

Here's a minimal bot that responds to Discord events:

```swift
import SwiftDisc

@main
struct BotMain {
    static func main() async {
        let token = ProcessInfo.processInfo.environment["DISCORD_TOKEN"] ?? "YOUR_BOT_TOKEN"
        let client = DiscordClient(token: token)
        
        do {
            // Connect with required intents
            try await client.loginAndConnect(intents: [
                .guilds,
                .guildMessages,
                .messageContent // Privileged intent - requires approval
            ])
            
            // Process events as they arrive
            for await event in client.events {
                switch event {
                case .ready(let info):
                    print("✅ Connected as: \(info.user.username)")
                case .messageCreate(let message):
                    print("💬 [\(message.channel_id)] \(message.author.username): \(message.content)")
                default:
                    break
                }
            }
        } catch {
            print("❌ Error: \(error)")
        }
    }
}
```

## Core Concepts

### Gateway Intents

Discord uses Gateway Intents to control which events your bot receives. Intents are divided into:

- **Standard Intents** (`.guilds`, `.guildMessages`) — Available to all bots
- **Privileged Intents** (`.messageContent`) — Require explicit approval in the Discord Developer Portal

⚠️ **Important:** The `.messageContent` intent is privileged and must be enabled in your bot's settings. Start with minimal intents and add more only as needed to reduce event volume and complexity.

#### Enabling Privileged Intents

1. Visit the [Discord Developer Portal](https://discord.com/developers/applications)
2. Select your application
3. Navigate to the "Bot" section
4. Enable required privileged intents under "Privileged Gateway Intents"

### DiscordClient

The main entry point for interacting with Discord:

```swift
let client = DiscordClient(token: "YOUR_BOT_TOKEN")
try await client.loginAndConnect(intents: [.guilds, .guildMessages])
```

### Event Processing

SwiftDisc uses AsyncSequence for elegant event processing:

```swift
for await event in client.events {
    switch event {
    case .ready(let info):
        // Bot is connected and ready
    case .messageCreate(let message):
        // New message received
    case .guildCreate(let guild):
        // Guild data received
    }
}
```

### REST API

Make direct API calls when needed:

```swift
let user = try await client.getCurrentUser()
try await client.sendMessage(channelId: "123456789", content: "Hello, Discord!")
```

## Current Implementation

**Version:** 0.7.0

SwiftDisc is in active development with the following components currently available:

### REST API
- GET/POST/PATCH/DELETE operations
- JSON encoding/decoding with detailed error decoding
- Per-route rate limiting with automatic retries and 429 handling
- Structured error types
- Initial endpoint coverage: Channels, Guilds, Interactions, Webhooks
- Message sending with embeds (title/desc/color/footer/author/thumbnail/image/timestamp/fields)

### Models
- Snowflake identifiers
- User, Channel, Message entities

### Gateway
- Connection scaffolding
- Identify/Heartbeat with ACK tracking, resume/reconnect
- Presence updates helper

### Client API
- `getCurrentUser()`
- `sendMessage()`
- `loginAndConnect()`
- `events` AsyncSequence
- Slash command management: create/list/delete/bulk overwrite (global/guild), options support

### Testing
- Basic initialization tests
- Mock infrastructure in development

## Architecture

SwiftDisc is built on these core principles:

1. **Type Safety** — Leverage Swift's type system to catch errors at compile time
2. **Modern Concurrency** — Embrace async/await and structured concurrency
3. **Clear Architecture** — Maintain strict boundaries between REST, Gateway, Models, and Client
4. **Respect Limits** — Honor Discord's rate limits and connection lifecycle requirements
5. **Cross-Platform First** — Support all Swift platforms from day one

### Production-Ready Strengths

- **Swift-native, async/await-first** — Embraces structured concurrency throughout (Gateway, REST, high-level routers)
- **Cross-platform, including Windows** — Unified URLSession-based WebSocket adapter, tuned HTTP/WebSocket sessions, CI for macOS and Windows
- **High-level developer ergonomics** — Prefix `CommandRouter` and `SlashCommandRouter` with typed accessors, subcommand paths, and error callbacks
- **Resilience by design** — Actor-based `GatewayClient` and serialized `EventDispatcher` prevent race conditions; exponential backoff and session resume
- **Modern message features** — Rich `Embed`, message `components` (buttons, selects), `attachments`, `mentions`, plus convenient send/edit helpers
- **Pragmatic REST coverage + rate limits** — Per-route bucket limiter with global handling and retry-after; growing endpoints to cover the documented API

## Examples

SwiftDisc includes several example bots:

- **Ping bot:** `Examples/PingBot.swift`
- **Prefix commands bot with help:** `Examples/CommandsBot.swift`
- **Slash commands bot:** `Examples/SlashBot.swift`

## Roadmap

### Gateway (Priority)
- Complete Identify, Resume, and Reconnect logic
- Robust heartbeat/ACK tracking with jitter
- Comprehensive intent support
- Priority event coverage: `READY`, `MESSAGE_CREATE`, `GUILD_CREATE`, `INTERACTION_CREATE`
- Sharding support
- Presence updates

### REST API
- Per-route rate limiting with automatic retries
- Detailed error payload decoding
- Initial endpoint coverage: Channels, Guilds, Interactions, Webhooks
- AsyncSequence as primary pattern with callback adapters

### High-Level API
- Command framework (prefix commands)
- Initial caching layer for users, guilds, channels, and recent messages
- Helper utilities for common bot patterns

### Cross-Platform
- Custom WebSocket adapter path for Windows compatibility (URLSession-based adapter used across platforms)
- Continuous integration for macOS and Windows
- Platform-specific optimizations

### Features
- Embeds support in message sending and interaction responses
- Minimal slash commands: create global/guild commands and reply to interactions

## Deployment

### Build & Run
- **Server/CLI:** Build with SwiftPM; run with environment variable `DISCORD_TOKEN`
- Use a process supervisor (systemd, launchd, PM2, or Docker) to keep the bot running

### Configuration
- Set required intents in the Discord Developer Portal
- Configure shard count if you operate at scale; use `ShardManager`

### Environment
- Enable logging (stdout/stderr) and retain logs
- Ensure outbound network access to Discord domains; time sync is recommended

### Scaling
- **Horizontal:** Multiple processes with shard ranges
- Respect REST and gateway limits; avoid per-second spikes

### Secrets
- Never commit tokens. Use environment variables or secret stores (Keychain/KeyVault/Parameter Store)

### CI/CD
- Use GitHub Actions CI provided (build/test/coverage)
- Add a deploy job to your infrastructure

## Security Best Practices

- Use environment variables for bot tokens
- Leverage secure storage on device platforms (Keychain, credential managers)
- Follow Discord's [developer policies](https://discord.com/developers/docs/policies-and-agreements/developer-policy)
- Be mindful when requesting privileged intents

## Community & Support

- **Discord Server:** [Join the community](https://discord.com/invite/r4rCAXvb8d) for support, announcements, and discussions
- **GitHub Issues:** Report bugs and request features
- **GitHub Discussions:** Ask questions and share your projects

## Contributing

Contributions are welcome! Please read the contributing guidelines before submitting pull requests.

## Acknowledgments

SwiftDisc adapts proven patterns from [discord.py](https://github.com/Rapptz/discord.py) (BSD-licensed), implementing them idiomatically for Swift. Key adaptations include intents, event dispatch, and rate limiting strategies.

## Versioning

This project follows [Semantic Versioning](https://semver.org/). See `CHANGELOG.md` for detailed release notes.

## License

SwiftDisc is released under the **MIT License**. See the LICENSE file for details.

---

*Built with ❤️ for the Swift and Discord communities*

**Repository:** https://github.com/M1tsumi/SwiftDisc