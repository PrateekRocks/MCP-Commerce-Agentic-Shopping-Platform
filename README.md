# MCP Commerce — Agentic Shopping Platform

**An open, modular, vendor-agnostic Agentic Commerce Platform designed to make shopping intelligent, conversational, and autonomous.**

MCP Commerce is an AI-powered commerce platform that combines Large Language Models (LLMs), Model Context Protocol (MCP), and agentic workflows to create an intelligent shopping experience.

The platform aims to help users discover products, compare options, understand product information, receive personalized recommendations, and complete shopping workflows through AI agents.

## Vision

Build a scalable, extensible, and cloud-independent Agentic Commerce ecosystem that can run locally or be deployed on AWS, GCP, Utho, or other infrastructure providers.

## Core Capabilities

- **AI Shopping Assistant:** Natural-language shopping conversations.
- **Agentic Workflows:** Multi-step reasoning and tool orchestration.
- **MCP Integration:** Standardized access to commerce tools and resources.
- **Product Discovery:** Intelligent product search and retrieval.
- **Product Comparison:** Compare products across specifications, features, and prices.
- **Personalized Recommendations:** Context-aware product suggestions.
- **LLM Provider Abstraction:** Support for AWS Bedrock and local models, with extensible provider adapters.
- **Authentication & Authorization:** Secure identity, RBAC, and tenant isolation.
- **Scalable Architecture:** Modular components designed for future horizontal scaling.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI |
| Agent Orchestration | LangGraph |
| MCP Server | FastMCP |
| Cloud LLM | AWS Bedrock |
| Local LLM | Ollama |
| Database | PostgreSQL |
| Cache | Redis |
| Vector Database | Qdrant |
| Object Storage | MinIO / S3 |
| Authentication | JWT, RBAC, optional AWS Cognito |
| Infrastructure | Docker, Docker Compose |

## Architecture Principles

- Modular monolith first, with clean service boundaries.
- Vendor-neutral infrastructure and provider abstractions.
- Local-first development with optional cloud integration.
- Security-first authentication and tenant isolation.
- Independent scaling of components when required.
- Observable, testable, and maintainable implementations.

