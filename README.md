# AGR Code Knowledge Graph

A Neo4j-based knowledge graph of Alliance Genome codebase using TreeSitter for cross-repository analysis and pipeline tracing.

## Overview

This project parses and analyzes Alliance Genome repositories to create a comprehensive knowledge graph, enabling:
- Cross-repository code analysis
- Pipeline flow tracing
- Dependency mapping
- Impact analysis
- Natural language queries via MCP interface

## Architecture

```
Alliance Repositories → TreeSitter Parser → Neo4j Graph → MCP Server → Query Interface
```

## Components

- **`/parsers`** - TreeSitter language parsers and extraction rules
- **`/neo4j`** - Graph schema, import scripts, and Cypher queries
- **`/scanner`** - Repository scanning and processing pipeline
- **`/mcp-server`** - MCP server for natural language graph queries
- **`/analysis`** - Analysis tools for pipeline tracing and dependency mapping
- **`/config`** - Configuration for repositories, parsers, and connections
- **`/tests`** - Test suite for all components
- **`/docs`** - Documentation and usage examples

## Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Configure Neo4j connection
cp config/neo4j.example.yml config/neo4j.yml
# Edit config/neo4j.yml with your Neo4j credentials

# Scan repositories and build graph
python scanner/scan_repositories.py

# Start MCP server
python mcp-server/server.py
```

## Supported Languages

- Python
- Java
- TypeScript/JavaScript
- Shell scripts
- YAML/JSON configurations

## Requirements

- Python 3.9+
- Neo4j 4.4+
- TreeSitter
- GitHub access to Alliance repositories

## License

MIT License - See LICENSE file for details

## Contributing

See CONTRIBUTING.md for development setup and contribution guidelines.