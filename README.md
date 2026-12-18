# Cockpit record2skill Privacy Policy

Last updated: December 18, 2026  
Applies to: Cockpit record2skill 0.4.20 and earlier releases distributed as Cockpit Extension.

## Purpose and scope

Cockpit record2skill connects your browser to Cockpit CLI and Cockpit Desktop to help you create, review, and run browser automation workflows. It supports browser control through the Chrome DevTools Protocol and recording of webpage interactions.

This policy describes data handled by the browser extension. It does not describe or make guarantees about subsequent processing by companion applications, AI agents, or model providers.

## Information handled

Depending on the features used, the extension handles:

- Page URLs, titles, tab identifiers, navigation events, and timestamps.
- Recorded interactions, including clicks, input values, selections, keyboard actions, and scrolling.
- Page context, including element text, labels, selectors, and screenshots.
- Relevant network requests and responses, including URLs, methods, status codes, headers, and body content.
- Automation commands, debugging events, and results exchanged with the connected Cockpit client.
- Local pairing information and credentials, an extension instance identifier, recording state, and diagnostics.

These data support recording, reviewing, executing, and exporting browser workflows. Page content, screenshots, input values, and network data may contain personal or sensitive information depending on the websites involved.

The extension includes sensitive-field redaction in parts of its recording processing. This is not a guarantee that every sensitive value is removed, particularly from screenshots or unstructured content. Review the workflow and recorded content before sharing it.

## Recording and automation

Packaged content scripts are installed on matching webpages and frames. Recording collection is controlled by recording state. Recording can be initiated through the extension interface or a connected Cockpit workflow.

During automation, commands from the connected client are passed to the browser, and results and events are returned to that client. Automation may cause the browser to interact with websites as part of the requested task.

## Local storage and retention

The extension uses Chrome local storage for persistent pairing and instance information, Chrome session storage for runtime state, and IndexedDB for recording sessions, events, and submission snapshots.

Closing the browser does not delete all recording history. Version 0.4.20 limits its IndexedDB recording history to 15 sessions, pruning older sessions as additional sessions are saved. This limit is not a time-based deletion guarantee and does not cover downloaded files or copies delivered to other applications.

You can delete eligible sessions through the recording-history interface. Downloaded files must be deleted separately. Deleting an extension recording does not delete copies previously sent to Cockpit or other recipients.

## Communication and recipients

Recording-delivery interfaces communicate with Cockpit on the same device through loopback HTTP endpoints. The CLI connection interface accepts loopback WebSocket host addresses such as 127.0.0.1 and [::1].

Sending a recording delivers its contents to the local Cockpit application. Sending or resending a recording from history can create a new Cockpit conversation with a separate copy of the recording. Preparing a downloadable recording archive can also send recording contents to that application for packaging. Automation commands and results are exchanged with the connected local client.

Local delivery does not guarantee that subsequent processing remains on the device. Connected applications and agents may have their own external-service configurations and data practices. Before connecting a client or sending a recording, review that application's privacy information and configuration to understand any onward transfer, retention, and deletion rules. This extension policy does not promise that such downstream services retain no data or process everything locally.

## Permissions

| Permission | Purpose |
| --- | --- |
| activeTab | Supports current-page access following extension invocation and visible-page capture for recording evidence. |
| alarms | Refreshes pairing and connection state with the local companion application. |
| debugger | Relays Chrome DevTools Protocol commands and events for connected browser automation. |
| downloads | Downloads prepared recording archives and monitors completion or failure. |
| sidePanel | Displays recording controls, recorded steps, and review and delivery actions. |
| scripting | Injects packaged recorder scripts and interface styles into task pages and frames. |
| storage | Maintains pairing information and recording state. |
| tabGroups | Visually groups Cockpit-connected tabs. |
| tabs | Reads relevant tab metadata and manages tabs used by workflows. |
| webNavigation | Responds to page loads and navigation changes and recognizes Cockpit workflow requests in page URLs. |
| Broad host access | Supports workflows across user-selected websites and frames and communication with local companion endpoints. |

## User controls

You can pause or stop recording, review and edit recorded steps, and delete saved recording sessions using the extension interface. Local edits and deletions do not retract data already delivered to another application. For those copies, use the recipient application's deletion controls or contact its operator.

## Changes and contact

Updates to this policy will be published on this page with a revised date.

For questions about this extension or its privacy practices, contact the repository maintainer through [GitHub Issues](https://github.com/stardust123456/cockpit-extension-privacy/issues). Do not include passwords, tokens, recordings, or other private data in a public issue.
