# Staffbase API Knowledge Base

This repository is a curated knowledge source for helping an AI assistant act as a practical Staffbase API expert.

## Purpose

Use this repository to:

- understand available Staffbase API endpoints
- identify the right API for a use case
- explain authentication and request requirements
- generate implementation guidance and example payloads
- connect multiple endpoints into real workflows
- inspect tags used for targeting and grouping users
- flag ambiguity or gaps in the documentation

This repo is designed for build support, not just endpoint lookup.

## Source of truth

The YAML files in `/specs` are the source of truth for:

- endpoint paths
- request methods
- parameters
- request bodies
- response schemas
- documented capabilities

If any example, markdown explanation, or workflow doc conflicts with a YAML file, trust the YAML file.

## Repository structure

- `/specs`  
  Raw API specification files by domain, including users, groups, pages, news, media, notifications, tags, and more

- `/examples`  
  Example request bodies and helper payloads for common tasks

- `GEM_INSTRUCTIONS.md`  
  Operating instructions for the AI assistant

- `COMMON_WORKFLOWS.md`  
  Multi-step workflows that connect endpoints into real implementation tasks

- `ENDPOINT_INDEX.md`  
  Quick lookup guide by use case and file

## How to use this repo

When answering a question or helping build something:

1. Identify the domain or use case
2. Find the relevant spec file in `/specs`
3. Use `ENDPOINT_INDEX.md` for fast navigation
4. Use `COMMON_WORKFLOWS.md` if the task spans multiple endpoints
5. Use `/examples` to provide practical payload guidance
6. If the docs are unclear, say so directly

## Expected behavior for the AI assistant

The assistant should:

- use the YAML files as the source of truth
- not invent undocumented endpoints or fields
- provide implementation-ready guidance when possible
- explain assumptions clearly
- call out ambiguity instead of pretending certainty
- recommend the safest practical path when there are multiple options

## Preferred answer style

When appropriate, answers should include:

- the recommended endpoint or workflow
- method and path
- required auth or permissions
- required and optional fields
- example request body
- expected response shape
- common pitfalls or unclear areas
- next best step if documentation is incomplete

## Important limitations

This repository may not fully answer every question. Some workflows may depend on:

- tenant-specific configuration
- permissions or role settings
- product behavior not fully described in the specs
- endpoints that are documented but underspecified
- read-only APIs that expose data for lookup but not full lifecycle management
- relationships across domains that are implied rather than explicit

In those cases, the assistant should say what is known, what is unclear, and what should be verified manually.

## Goal

The goal is not for the assistant to sound confident.

The goal is for the assistant to help build safely, quickly, and accurately using the documented Staffbase APIs.