# Git Authentication

## Overview

Configured SSH key authentication between Ubuntu Server (`ubuntu-srv01`) and GitHub for secure Git operations.

Previously, Git operations used HTTPS authentication with a Personal Access Token (PAT). The repository was migrated to SSH authentication to improve workflow and align with common enterprise practices.

## Purpose

SSH authentication provides:

- Secure authentication without entering credentials for every Git operation
- Ability to manage infrastructure code directly from the Ubuntu server
- A workflow similar to professional development and infrastructure environments

## Configuration

### SSH Key Generation

Created an Ed25519 SSH key pair:

```bash
ssh-keygen -t ed25519 -C "ubuntu-srv01-homelab"
