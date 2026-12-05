[![M8ven Score](https://m8ven.ai/badge/mcp/rubiiinnn-remote-mcp-server-3mgeq2?v=60b601abb17f8569a5d4e8b0aff56575)](https://m8ven.ai/mcp/rubiiinnn-remote-mcp-server-3mgeq2?s=readme)
# Remote MCP Server – Expense Tracker

A remote **Model Context Protocol (MCP) server** that enables AI assistants to interact with an expense-tracking system through natural language.

## Overview

This project demonstrates how remote MCP servers connect AI applications with external tools and databases. Built using Python, FastMCP and SQLite, it allows an AI assistant to manage and retrieve expense information through structured MCP tools.

## Key Features

- **Add Expenses:** Record expenses with amount, date, category and notes.
- **List Expenses:** Retrieve expense records within a specified date range.
- **Expense Summarization:** Generate category-wise expense summaries and total spending statistics.
- **Category Resource:** Access predefined expense categories through an MCP resource.
- **Database Persistence:** Store expense records using SQLite.
- **Remote MCP Communication:** Connect an AI client to a remotely hosted MCP server through a local proxy.

## Final Results

The project demonstrates a working remote expense-management workflow in which an AI assistant can:

- Add new expense entries through natural language requests.
- Retrieve previously stored expenses.
- Filter expense records by date range.
- Summarize spending across different categories.
- Access structured expense-category information.

It demonstrates how MCP enables AI assistants to interact with external services and persistent databases rather than relying only on conversational responses.

## Tech Stack

- Python
- Model Context Protocol (MCP)
- FastMCP
- SQLite
- UV
- JSON

## Project Structure

- `main.py` – Remote MCP server implementation
- `proxy.py` – Local proxy for connecting the MCP client to the remote server
- `expenses.db` – SQLite expense database
- `categories.json` – Expense category definitions
- `pyproject.toml` – Project dependencies and configuration
- `uv.lock` – Dependency lock file

## Learning Outcomes

- Understanding MCP architecture and tool integration.
- Working with remote MCP server communication.
- Connecting AI assistants to external databases.
- Understanding client-proxy-server architecture.
- Using FastMCP to expose tools and resources.

