# her · Returning to a conversation

A React and TypeScript companion prototype exploring how a person can return to a familiar conversation, choose how to interact and revisit earlier messages.

![A conversation across visits](docs/overview.svg)

## A fictional interaction

> **First visit** — “Help me think through a weekend photography project.”  
> **Return visit** — “Where did I leave the idea about photographing old shop signs?”

The design question is whether someone can recover the earlier discussion through conversation history. These lines illustrate a scenario and are not user logs or generated responses.

## Product architecture

```mermaid
flowchart TD
  A[Sign in] --> B{Returning user?}
  B -->|First visit| C[Create companion profile]
  B -->|Return| D[Choose existing companion]
  C --> E[Choose conversation mode]
  D --> E
  E --> F[Chat interface]
  G[Conversation history] --> F
  F --> H[Continue the conversation]
```

## What the prototype covers

| Layer | Responsibility |
| --- | --- |
| Onboarding | Configure the companion before starting a conversation. |
| Conversation mode | Choose the style of interaction for the session. |
| Signed-in chat | Bring the profile, earlier exchanges and new messages together. |
| Backend | Supabase supports the signed-in application flow. |

## What still needs evaluation

Can someone distinguish the active profile from a previous one? Can they locate an earlier message without depending on model recall? What happens when a device permission is declined?

The interface presents voice and camera controls. End-to-end multimodal performance and long-term memory accuracy remain unverified. The application source and personal conversations stay outside this case study.
