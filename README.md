# jarvis-minecraft-manager
Self-hosted Minecraft maintenance and Discord automation assistant
# J.A.R.V.I.S. — Minecraft Manager

A self-hosted Minecraft server management and automation assistant designed to simplify modpack maintenance, improve reliability, and integrate server operations with Discord.

## Project Overview

J.A.R.V.I.S. is a personal, non-commercial project developed for a private Minecraft community. It combines automated maintenance tools with human approval and infrastructure security controls.

## Current Features

- Persistent Discord bot with slash commands.
- Restricted Minecraft server startup and status controls.
- Mod request collection and preliminary compatibility evaluation.
- Modrinth API integration.
- Version and dependency identification.
- Client/server mod classification records.
- Private administrator approval messages.
- Discord forum webhook integration.

## Development Roadmap

- CurseForge API integration.
- Separate client and server modpack generation.
- Automated weekly maintenance planning.
- Comprehensive compatibility rehearsals.
- Verified release distribution.
- Batch-specific administrator approval.
- Backup and rollback automation.

## Security and Approval

Community members are restricted to predefined Minecraft-related actions. They cannot access the host operating system, execute terminal commands, or directly install mods.

New mod additions are queued for weekly maintenance rather than immediately installed. Live changes require administrator approval, compatibility testing, and backup verification.

## CurseForge API Usage

The intended CurseForge integration will identify installed projects, check compatible mod updates, resolve dependencies, and generate CurseForge-compatible modpack manifests.

The project is designed to respect mod authors' distribution permissions and official download workflows. It is not intended to independently redistribute restricted mod files or bypass platform controls.

## Project Status

Active development and private testing.

This repository currently provides public project documentation. Private deployment credentials and infrastructure configuration are not published.

## Monetization

None. J.A.R.V.I.S. is a personal, non-commercial project.
