# Chatbase iOS Example App: SwiftUI Chat Interface for an AI Agent

This is a sample iOS app showing how to build a chat interface for a Chatbase AI agent on the [ChatbaseSDK](https://github.com/Chatbase-co/chatbase-ios-sdk). Built with SwiftUI.

## What it does

- Streams agent responses in real time into SwiftUI bindings via `ConversationState`
- Lists previous conversations with paginated message history
- Registers client-side tools the agent can invoke mid-turn:
  - `package_status` — a synchronous tool that returns an object payload (or `{"error": ...}` for missing input)
  - `change_background` — an async tool that opens a color picker, suspends until the user picks, and surfaces cancel as an error payload
- Identifies the end user via a JWT (agent identity verification)
- Supports message feedback (thumbs up/down) and message retry

## Setup

1. Open `tatbeeqMa7mool.xcodeproj` in Xcode.

2. Create a file called `Secrets.xcconfig` in the project root (next to `.xcodeproj`):

```
AGENT_ID = your-chatbase-agent-id
```

`API_BASE_URL` is optional — omit it and the SDK uses `https://www.chatbase.co/api/sdk`. To point at a local instance, add:

```
SLASH = /
API_BASE_URL = http:$(SLASH)$(SLASH)localhost:3000/api/sdk
```

xcconfig reads `//` as a comment, so a literal URL truncates to `http:` and requests fail. Use `$(SLASH)`, and don't quote the value.

3. In Xcode, wire the xcconfig to your build configuration:
   - Click the blue project icon in the navigator
   - Go to Info tab, then Configurations
   - Set Debug to use `Secrets`

4. Make sure `Info.plist` is registered in Build Settings (search "Info.plist File" and set it to `tatbeeqMa7mool/Info.plist`).

5. The ChatbaseSDK package should resolve automatically. If not, go to File > Packages > Resolve Package Versions.

6. Build and run (Cmd+R).

## Project structure

```
tatbeeqMa7mool/
  ViewModels/
    AuthViewModel.swift
    ChatViewModel.swift
    ConversationListViewModel.swift
  Views/
    AuthSheet.swift
    ChatView.swift
    ConversationListView.swift
    MessageBubbleView.swift
    TypingIndicator.swift
  tatbeeqMa7moolApp.swift
  Info.plist
```

The app depends on [ChatbaseSDK](https://github.com/Chatbase-co/chatbase-ios-sdk) for all API communication, models, streaming, and the observable `ConversationState`.

## Preview
<img width="301" height="655" alt="image" src="https://github.com/user-attachments/assets/383d910a-294c-4008-a41f-75528c14197f" />

## Frequently asked questions

### How do I build a chat interface for a Chatbase agent in SwiftUI?

Use the [ChatbaseSDK](https://github.com/Chatbase-co/chatbase-ios-sdk). It handles all API communication, models, streaming and the observable `ConversationState`. This app is a working example built with SwiftUI.

### How do I run the example app?

Open `tatbeeqMa7mool.xcodeproj` in Xcode, create `Secrets.xcconfig` with `AGENT_ID = your-chatbase-agent-id`, wire it to your Debug configuration, and build and run with Cmd+R. See Setup above for every step.

### What does the example app show?

Real-time streaming of agent responses, previous conversations with paginated history, client-side tools the agent can invoke mid-turn, end-user identification with a JWT, and message feedback (thumbs up/down) and retry.
