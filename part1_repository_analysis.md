Task: Python Repository Selection

Based on the analysis of the provided 5 GitHub repositories, the following table identifies which are **strictly Python-based** (where Python is the primary language and the core of the application) versus those that are mixed-language or platforms.

| Repository | Primary Language | Strictly Python? | Reasoning |
| :--- | :--- | :--- | :--- |
| **aio-libs/aiokafka** | Python (~93%) | **Yes** | Client library written in Python for Asyncio. |
| **beetbox/beets** | Python (~96%) | **Yes** | CLI application and library manager written in pure Python. |
| **FoundationAgents/MetaGPT** | Python (~97%) | **Yes** | Multi-agent framework written primarily in Python. |
| **airbytehq/airbyte** | Python / Java / Kotlin | No | Large ELT platform with Java backend and Python connectors. |
| **artefactual/archivematica** | Python / Shell / Others | No | Mixed ecosystem (Python core but heavy reliance on external tools/scripts). |

# Detailed Analysis of Strictly Python Repositories

1. aio-libs/aiokafka
**Primary Purpose/Functionality**: `aiokafka` is a client for Apache Kafka built on top of Python's `asyncio` library. It provides high-performance, asynchronous producer and consumer capabilities for Kafka, allowing integration with modern Python async web frameworks.
**Key Dependencies**: `asyncio` (standard lib), `kafka-python` (historically, for protocol parsing), `zlib`/`lz4`/`snappy` (for compression).
**Main Architecture Patterns**: Asynchronous Event Loop pattern. It utilizes Python's `async/await` syntax to handle non-blocking I/O operations with Kafka brokers. It implements the Kafka protocol state machine asynchronously.
**Target Use Case or Domain**: High-throughput distributed systems, real-time data streaming applications, and microservices using Python `asyncio` (e.g., with FastAPI or Aiohttp) that need to interact with Kafka.

2. beetbox/beets
**Primary Purpose/Functionality**: Beets is a media library management system for obsessive music geeks. It catalogs music, automatically fixing metadata (tags) using MusicBrainz, and organizes file structures.
**Key Dependencies**: `mutagen` (for tag handling), `requests` (for API calls), `jellyfish` (for string matching), `unidecode`.
**Main Architecture Patterns**: Plugin Architecture. The core is a lightweight metadata database and CLI, while most functionality (fetching lyrics, fetching art, transcoding) is implemented as plugins that hook into the core events.
**Target Use Case or Domain**: Personal music collection management, audio archiving, and automated metadata curation for audiophiles and archivists.

3. FoundationAgents/MetaGPT
**Primary Purpose/Functionality**: MetaGPT is a multi-agent framework that assigns different roles (Product Manager, Architect, Engineer, etc.) to GPT models to collaboratively solve complex software tasks. It aims to generate an entire software project from a one-line requirement.
**Key Dependencies**: `openai` (or other LLM clients), `langchain` (often used for chaining), `pydantic` (for data validation), `cohere`.
**Main Architecture Patterns**: Multi-Agent System (MAS). It uses a "Standardized Operating Procedure" (SOP) pattern where agents pass structured messages (artifacts) like PRDs, Design Docs, and Code between specific roles in a defined workflow.
**Target Use Case or Domain**: Automated software engineering, rapid prototyping, and complex task solving using Large Language Models (LLMs).
