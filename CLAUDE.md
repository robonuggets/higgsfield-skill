# Higgsfield MCP Skill

This repo installs the `higgsfield` skill into Claude Code. It wraps the Higgsfield MCP — one connector that exposes 30+ image and video models (Seedance 2.0, Sora 2, Veo, Kling, Nano Banana Pro, GPT Image 2, Flux, Hailuo, Soul, Cinema Studio).

## Skill location

`.claude/skills/higgsfield/SKILL.md`

## When the skill activates

Triggers on "higgsfield", "higgsfield mcp", or any image/video generation request when the user already has a Higgsfield subscription.

## Setup

The skill itself walks through the install — `claude mcp add` + `/mcp` OAuth. No API keys needed.

## Decision rule

Only use Higgsfield if the user already pays for the subscription ($39/mo Plus plan and up). Don't push someone to subscribe for one project.
