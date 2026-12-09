# Diagram Motion for Claude

Design architecture diagrams and animate how they behave, step by step. Claude draws into the diagram you have open in the Diagram Motion desktop app, and you watch it appear.

## What's in it

- `skills/design`: how Claude plans, builds and checks a diagram and its scenarios.
- `.mcp.json`: connects Claude to the app through the `diagram-motion-mcp` command.

## Requirements

The [Diagram Motion](https://diagram-motion.dev) desktop app. It installs the `diagram-motion-mcp` command this plugin starts.

## Usage

Open or create a diagram in the app, then ask Claude for what you want to see. For example:

> GKE behind Fastly, with a scenario for a regional failover.

Claude asks a few questions first (purpose, audience, scope), then builds the diagram and its scenarios. The app is read only while Claude works and hands control back when it is done.

## Data and privacy

The plugin runs one program on your computer, `diagram-motion-mcp`, which comes with the app. It reads and edits the diagram open in the app and the app's data folder. It sends nothing to any server and collects no analytics.

If a diagram needs a vendor icon pack (AWS, Azure, Google Cloud and others), Claude shows you the vendor's terms and asks first. Only after you agree does the app download the pack, from the vendor's own website.
