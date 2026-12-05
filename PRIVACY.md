# Zenith Privacy Policy

**Effective December 5, 2026**

Zenith is a Discord bot operated by **hardstucksilver_123**. This policy applies to the bot and its related dashboard and transcript features where available. For privacy questions or data requests, contact the operator through the [Zenith Support server](https://discord.gg/SGhtuYGqNA).

## Information Zenith processes

- **Discord account and server information.** Zenith receives Discord identifiers and information such as usernames, display names, avatars, role memberships, permissions, and account or join dates as needed. It uses this information for command access, join checks, moderation and staff logs, member perks, ticket routing, and other configured features. Server settings include identifiers for configured channels and roles, command prefixes, and feature options.
- **Commands, messages, and attachments.** Zenith processes command inputs and, for features that need it, reads server messages or channel history. This includes identifying supported third-party bot results and donation confirmations, matching opted-in Highlights keywords, recording missed mentions for AFK, classifying staff events, and running configured moderation and logging. Depending on the feature, Zenith may process message text, mentions, embeds, attachments, components, or related metadata.
- **Records produced by features.** Zenith may keep ticket and moderation records, appeal status, role and channel assignments, Highlights keywords, and activity, credit, donation, payout, auction, or event records. Staff credits, for example, may retain the credit amount, matched trigger, and a source message link. Features that preserve content include AFK excerpts, configured moderation and message logs, and ticket or event transcripts. Transcripts may include message authors, timestamps, message bodies, and references to attachments or other content.
- **Dashboard and integrations, where available.** Discord sign-in supplies identity and server permission information to determine which servers and tools you can access. Zenith uses session records and cookies for sign-in. If you authorize a supported integration, it can receive the data returned by actions you authorize within the permissions granted to it.
- **Support and diagnostics.** If you contact support, Zenith may process the information you provide to handle your request. Operational logs and diagnostics may contain identifiers, timestamps, errors, and feature activity needed to operate and troubleshoot the service.

Zenith uses this information to provide, secure, and maintain its configured features. Zenith does not sell Discord data or use it for targeted advertising, user profiling, or training or fine-tuning AI models.

## Optional AI features

Where enabled, AI assistance may send a prompt and the context needed to answer it to the configured model provider. Depending on the feature and deployment, this can include conversation history, supplied attachments, or script and configuration context. Enabled ticket AI may send relevant ticket conversation excerpts and server-provided help material to Groq for replies or summaries. Other supported model providers include OpenRouter and its selected inference provider, DeepSeek, and Anthropic, depending on configuration. Zenith uses these services for inference.

## Who receives the information

Discord delivers commands, messages and events and hosts outputs Zenith sends back to Discord. Zenith’s hosting and MongoDB services handle its application data and storage. Hosted transcript features may use GitHub for storage and a transcript service, such as the Render-hosted viewer, to deliver the files.

Configured logs and outputs may be visible to members or staff who can access their destination. Treat a shareable transcript link as sensitive and share it only with people who should see the transcript. Zenith may share information with its service providers to operate the relevant feature, with a third party at your express direction, or when required by law.

## Retention

Zenith processes many messages without keeping a separate copy. Saved settings, feature records, and logs are kept for as long as needed for their purpose, subject to applicable deletion requests and legal requirements. Records posted into a Discord channel are also subject to Discord’s and that server’s controls.

- In versions with saved AFK digests, undelivered excerpts are scheduled to expire after seven days. Successful delivery clears the delivered entries.
- Where the GitHub transcript cleanup is enabled, it looks for hosted transcript files older than seven days. A hosted file and a database transcript record are separate copies.
- Transcript records, appeals, AI sessions and other stored records follow the expiry rules of the relevant feature where an expiry is configured. Other records are retained as needed for the feature or to meet legal obligations.

## Choices and data requests

Server administrators choose which available features to enable and where logs are sent. Members can manage their Highlights keywords and AFK status using Zenith’s controls. To request access to, correction of, or deletion of data Zenith holds about you, contact the operator through the [Zenith Support server](https://discord.gg/SGhtuYGqNA). Identify the Discord account and, if relevant, the server and feature involved. We may verify that you are authorized to make the request. Please do not send passwords or tokens.

Zenith will promptly update or delete applicable data in response to a valid request, subject to legally required retention. For information held by Discord, see [Discord’s Privacy Policy](https://discord.com/privacy).

## Security and changes

Zenith uses access controls and permission checks to limit access to stored information and bot features. Report suspected unauthorized access through the support server. This page will be updated when Zenith’s data practices change.

See also [Zenith’s Terms of Service](TERMS.md).
