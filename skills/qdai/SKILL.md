---
name: qdai
description: >-
  Verify whether an official QuickDeploy AI command-line interface is
  available and find its published installation and usage guidance. Use when
  a user asks to install or use the QuickDeploy CLI.
license: MIT
compatibility: "Requires access to current official QuickDeploy release documentation"
metadata:
  category: deployment
  publisher: QuickDeploy AI
---

# QuickDeploy CLI guidance

The original CLI proposal did not identify a released package or a confirmed
command interface. Do not treat example package names or commands from that
proposal as installation instructions.

1. Check current public QuickDeploy AI release and documentation sources,
   starting with the [official organization](https://github.com/QuickDeployAI)
   and [documentation site](https://docs.quickdeploy.ai/). Verify the package
   identity, publisher, supported platforms, and install and usage instructions
   against a current official release before recommending or running commands.
2. If those sources are unavailable or do not document a released CLI, say
   that the CLI's availability and commands could not be verified. Do not
   invent a package name, authentication flow, or deployment command.
3. If the user needs a platform capability now, consult the applicable
   QuickDeploy documentation or another installed QuickDeploy skill, and
   describe only the functionality its current official sources support.

Do not request credentials in chat or place secret values in commands, logs,
or skill files.
