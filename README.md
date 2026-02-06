# Halo AI

Your intelligent assistant for managing product initiatives through structured approval processes.

## What is Halo AI?

Halo AI helps product teams guide initiatives through approval stages:
- **PRD** (Product Requirements Document)
- **UX** (User Experience Design)
- **Architecture** (Technical Architecture)
- **Epics & Stories** (Development Breakdown)
- **Readiness** (Go/No-Go Decision)

It uses GitHub Pull Requests as approval gates and creates Jira tickets for visibility and tracking.

## Installation

Install as a Claude Code skill:

```bash
npx skills add kikeacevedo/halo-ai-skill
```

## Usage

After installation, simply tell Claude:

- "I want to use Halo AI"
- "Help me with Halo AI"
- "Start a new initiative with Halo AI"
- "Check my approval status"

Halo AI will:
1. Automatically install required tools (gh CLI, Atlassian CLI)
2. Help you authenticate with GitHub and Jira
3. Guide you through finding or setting up a project
4. Create and advance initiatives through approval stages

## Prerequisites

Halo AI will help install these automatically:
- **Homebrew** (macOS) - Package manager
- **Git** - Version control
- **GitHub CLI (gh)** - For repo operations and PRs
- **Atlassian CLI (acli)** - For Jira ticket creation

## Features

- **Auto-installation**: Missing tools are installed automatically
- **Smart authentication**: Guides through GitHub and Jira auth
- **Project discovery**: Lists your GitHub repos to choose from
- **Confirmation prompts**: Asks before external actions (push, PRs, tickets)
- **Progress tracking**: Maintains initiative state and timeline

## Example Conversation

```
User: I want to use Halo AI

Halo AI: Let me check your setup...
         ✅ Git installed
         ✅ GitHub CLI installed
         ✅ GitHub authenticated
         ✅ Atlassian CLI installed
         ✅ Jira authenticated
         
         Which project do you want to work on? Here are your recent repos:
         1. HALO/product-alpha
         2. HALO/feature-beta
         ...

User: product-alpha

Halo AI: Working with HALO/product-alpha.
         What would you like to do?
         1. Create a new initiative
         2. Check status of existing initiatives
         3. Advance an initiative to next stage
```

## License

MIT
