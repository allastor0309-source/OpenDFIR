# OpenDFIR

<p align="center">
  <img src="docs/images/logo.png" width="180" alt="OpenDFIR Logo">
</p>

<h3 align="center">
Open-source AI platform for Digital Forensics, Incident Response and OSINT
</h3>

<p align="center">
AI-assisted investigation workflows powered by local and cloud language models.
</p>

---

> **Status:** 🚧 Early Development (Pre-MVP)

OpenDFIR is an open-source platform designed to assist digital investigators, DFIR professionals, incident responders and OSINT researchers by combining modern Large Language Models with investigation tools and structured workflows.

Unlike general-purpose AI assistants, OpenDFIR focuses on investigation-specific tasks such as evidence analysis, IOC extraction, timeline generation and report drafting while keeping sensitive data under the user's control.

---

# Vision

Modern cyber investigations require analysts to switch between dozens of tools, websites and data formats.

OpenDFIR aims to provide a unified AI workspace capable of orchestrating local and cloud models together with investigation tools.

The long-term goal is to reduce repetitive work and allow investigators to focus on analysis rather than manual data processing.

---

# Why OpenDFIR?

Current investigation workflows often involve:

- log analysis
- IP intelligence
- WHOIS
- ASN lookups
- DNS analysis
- malware intelligence
- IOC extraction
- evidence review
- report writing

OpenDFIR combines these workflows into a single AI-assisted environment.

---

# Core Principles

✅ Local-first

Sensitive evidence should remain on the investigator's computer whenever possible.

---

✅ Open Source

Core components are intended to be fully open source.

---

✅ Model Agnostic

Works with multiple LLM providers.

Examples include:

- Ollama
- LM Studio
- OpenRouter
- Anthropic
- OpenAI
- Google Gemini
- Mistral AI

---

✅ Modular

Every capability should be implemented as an independent module or MCP server.

---

# Planned Features

## Investigation Assistant

- AI-assisted investigations
- Evidence summarization
- Timeline generation
- Relationship analysis
- Investigation planning

---

## Evidence Analyzer

Support for:

- PDF
- DOCX
- TXT
- CSV
- JSON
- HTML
- EML

Future:

- PCAP
- Registry hives
- Memory analysis

---

## IOC Extraction

Automatic extraction of:

- IP addresses
- Domains
- URLs
- Email addresses
- Hashes
- Cryptocurrency wallets
- Usernames
- File paths

---

## Threat Intelligence

Planned integrations include:

- RIPE
- Shodan
- VirusTotal
- Censys
- AbuseIPDB
- URLScan
- GreyNoise
- MalwareBazaar
- AlienVault OTX

---

## AI Providers

Designed to work with:

### Local

- Ollama
- LM Studio

### Cloud

- Anthropic
- OpenAI
- Google Gemini
- OpenRouter
- Mistral AI

---

## MCP Ecosystem

Planned MCP integrations:

- Filesystem
- GitHub
- PostgreSQL
- Terminal
- Docker
- Shodan
- RIPE
- VirusTotal

---

# Architecture

```
                        User

                          │

                    OpenDFIR Agent

                          │

      ┌───────────────────┼────────────────────┐

   Local Models        Cloud Models         MCP Servers

   Ollama              Claude              Filesystem
   LM Studio           GPT                 GitHub
   Magistral           Gemini              Terminal
   Qwen                Mistral             PostgreSQL
                                            RIPE
                                            VirusTotal
                                            Docker
                                            Shodan

                          │

                      Investigation Engine

                          │

                  Evidence Analysis Pipeline

                          │

                   Reports • Timeline • RAG
```

---

# Roadmap

## Phase 1

- Hermes integration
- Ollama support
- Filesystem
- Terminal

## Phase 2

- RAG
- PDF processing
- DOCX processing

## Phase 3

- RIPE
- WHOIS
- DNS
- Shodan

## Phase 4

- VirusTotal
- IOC Engine
- Timeline Engine

## Phase 5

- Report Generator
- Investigation Workspace
- Collaboration

---

# Intended Users

OpenDFIR is designed for:

- Digital Forensics (DFIR)
- Incident Response
- SOC Analysts
- CERT Teams
- Threat Hunters
- OSINT Researchers
- Security Researchers
- Cybersecurity Students

---

# Security & Privacy

OpenDFIR follows a local-first philosophy.

Users decide:

- which model to use
- which evidence leaves the machine
- which APIs are enabled

No cloud provider is required for basic functionality.

---

# Research Goals

The project explores how frontier language models can improve investigation workflows while preserving investigator control over sensitive information.

Research areas include:

- AI-assisted evidence analysis
- Retrieval-Augmented Generation (RAG)
- Multi-agent orchestration
- Local vs cloud model evaluation
- Responsible AI in DFIR

---

# Contributing

Contributions are welcome.

Planned contribution areas:

- MCP servers
- Investigation modules
- Documentation
- Prompt engineering
- Benchmarks
- Testing

---

# License

Planned license:

Apache License 2.0

---

# Current Status

🚧 Pre-MVP

The project is currently in the architecture and research phase.

Public roadmap and development updates will be published as implementation progresses.

---

# Contact

GitHub Discussions (planned)

Discord (planned)

Website (planned)
