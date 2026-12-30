# Learn to Cloud Phase 3 Capstone: Journal API

[![CI](https://github.com/madebymarko/journal-starter/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/madebymarko/journal-starter/actions/workflows/ci.yml)

> **About this fork.** This is my work on the Learn to Cloud Phase 3 capstone. The course supplied the project
> structure, database layer, tests and guides. I added:
>
> - `GET` and `DELETE` for a single entry, with 404 handling
> - validated partial updates with a Pydantic model
> - structured logging
> - AI analysis of an entry: a strict JSON schema request, treatment of the entry as data rather than
>   instructions, and checks for refused, empty or invalid responses
>
> It runs on AWS through my Terraform in [cloud-api](https://github.com/madebymarko/cloud-api).
> To run it locally, follow [project setup](docs/02-project-setup.md).

Welcome to [Learn to Cloud's](https://learntocloud.com) Phase 3 capstone. You will be guided to building a journal API with **FastAPI**, **PostgreSQL**, structured logging, input validation, and AI-powered entry analysis.

## Capstone

These chapters will guide you and are meant to be completed in order. Each chapter builds on the previous one, so do not skip ahead. 

1. [Check the prerequisites](docs/01-prerequisites.md)
2. [Set up the project](docs/02-project-setup.md)
3. [Run the API](docs/03-run-the-api.md)
4. [Build GET for one entry](docs/04-get-entry.md)
5. [Build DELETE for one entry](docs/05-delete-entry.md)
6. [Add input validation and debug a partial update](docs/06-input-validation.md)
7. [Use logs to understand the API](docs/07-logging.md)
8. [Set up an AI provider](docs/08-ai-setup.md)
9. [Build AI-powered analysis](docs/09-ai-analysis.md)
10. [Finish the capstone](docs/10-finish.md)

**[Start the capstone →](docs/01-prerequisites.md)**

## Reference

This is additional reference material for the capstone in case you want to explore further or need help:

- [Testing and CI](docs/reference/testing-and-ci.md)
- [Troubleshooting](docs/reference/troubleshooting.md)
- [Sync your fork with upstream](docs/reference/upstream-sync.md)
- [Explore your database](docs/reference/explore-database.md)

> **Learning environment only:** This application has no authentication or
> per-user data isolation. Do not expose it publicly or store personal or
> sensitive journal content in it.

## License

MIT License - see [LICENSE](LICENSE).
