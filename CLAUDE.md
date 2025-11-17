# CLAUDE.md - AI Assistant Development Guide

**For:** AI assistants (Claude, GPT-4, etc.) working on the reddit-mcp codebase
**Last Updated:** 2025-11-17
**Project Version:** 0.1.0

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Codebase Structure](#codebase-structure)
3. [Architecture Overview](#architecture-overview)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Testing Guidelines](#testing-guidelines)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)
9. [Important Context](#important-context)

---

## Quick Start

### Project Overview
Reddit MCP Server is a **single-file Python application** that implements the Model Context Protocol (MCP) to bridge AI assistants with Reddit's API via PRAW.

### Tech Stack
- **Language:** Python 3.10+
- **Framework:** FastMCP (MCP server implementation)
- **Reddit API:** PRAW (Python Reddit API Wrapper)
- **Package Manager:** uv (modern Python package manager)

### Repository Location
```
Working Directory: /home/user/reddit-mcp
Git Branch Pattern: claude/document-repo-status-*
```

### Essential Files
- **server.py** (663 lines) - Entire MCP server implementation
- **pyproject.toml** - Project metadata and dependencies
- **README.md** - User-facing documentation
- **.env.example** - Environment variable template

---

## Codebase Structure

### File Organization

```
reddit-mcp/
├── server.py              # ⭐ MAIN FILE - All server logic
│   ├── Lines 1-52:    Initialization & imports
│   ├── Lines 54-366:  Helper functions
│   └── Lines 367-663: MCP tool definitions
│
├── pyproject.toml         # Project configuration
├── uv.lock                # Locked dependencies
├── README.md              # User documentation
├── LICENSE                # MIT License
├── .env.example           # Credential template
├── .python-version        # Python 3.10
├── .gitignore             # Python ignores
└── Demo.png               # Screenshot demo
```

### server.py Internal Structure

```python
# Lines 1-52: INITIALIZATION
import json, logging, os, typing, datetime, time
from mcp.server.fastmcp import FastMCP
import praw

# Setup logging
# Initialize FastMCP server
# get_reddit_client() - Reddit client factory
# reddit = get_reddit_client()

# Lines 54-366: HELPER FUNCTIONS

## Formatting Functions (Format data for display)
_format_timestamp(timestamp) -> str
_format_user_info(user) -> str
_format_post(post) -> str
_format_subreddit(subreddit) -> str
_format_comment(comment) -> str

## Analysis Functions (AI-driven insights)
_analyze_user_activity(karma_ratio, is_mod, account_age_days) -> str
_analyze_post_engagement(score, ratio, num_comments) -> str
_analyze_subreddit_health(subscribers, active_users, age_days) -> str
_analyze_comment_impact(...) -> str

## Recommendation Functions (Strategic advice)
_get_user_recommendations(karma_ratio, is_mod, account_age_days) -> str
_get_best_engagement_time(created_utc, score) -> str
_get_subreddit_engagement_tips(subreddit) -> str

## Validation Functions
_check_post_exists(post_id) -> bool
_check_user_auth() -> bool

# Lines 367-663: MCP TOOLS (8 total)

@mcp.tool()
def get_user_info(username: str) -> str
    # User profile with engagement analysis

@mcp.tool()
def get_top_posts(subreddit: str, time_filter: str, limit: int) -> str
    # Fetch top posts with analysis

@mcp.tool()
def get_subreddit_info(subreddit_name: str) -> str
    # Basic subreddit information

@mcp.tool()
def get_trending_subreddits() -> str
    # Popular subreddits

@mcp.tool()
def get_subreddit_stats(subreddit: str) -> str
    # Detailed subreddit analysis

@mcp.tool()
def create_post(subreddit, title, content, flair, is_self) -> str
    # Create post (requires auth)

@mcp.tool()
def reply_to_post(post_id, content, subreddit) -> str
    # Reply to post (requires auth)

@mcp.tool()
def reply_to_comment(comment_id, content, subreddit) -> str
    # Reply to comment (requires auth)
```

---

## Architecture Overview

### MCP Server Pattern

```
┌─────────────────────────────────────────────────────────────┐
│                     AI Assistant                             │
│               (Claude Desktop / Cursor)                      │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           │ MCP Protocol
                           │
┌──────────────────────────▼───────────────────────────────────┐
│                  FastMCP Server                              │
│                   (server.py)                                │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 8 MCP Tools (@mcp.tool() decorated functions)      │    │
│  │ - get_user_info                                     │    │
│  │ - get_top_posts                                     │    │
│  │ - get_subreddit_info                                │    │
│  │ - get_trending_subreddits                           │    │
│  │ - get_subreddit_stats                               │    │
│  │ - create_post (auth)                                │    │
│  │ - reply_to_post (auth)                              │    │
│  │ - reply_to_comment (auth)                           │    │
│  └────────────────────────────────────────────────────┘    │
│                           │                                  │
│  ┌────────────────────────▼────────────────────────────┐   │
│  │ Helper Functions                                     │   │
│  │ - Formatters (display logic)                         │   │
│  │ - Analyzers (AI insights)                            │   │
│  │ - Recommenders (strategic advice)                    │   │
│  │ - Validators (data checking)                         │   │
│  └────────────────────────────────────────────────────┘    │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │
                            │ PRAW (Python Reddit API Wrapper)
                            │
┌───────────────────────────▼──────────────────────────────────┐
│                      Reddit API                              │
│              (OAuth2 + REST endpoints)                       │
└──────────────────────────────────────────────────────────────┘
```

### Authentication Modes

1. **Read-Only Mode** (client credentials only)
   - Requires: `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`
   - Allows: Fetching public data
   - Tools: get_user_info, get_top_posts, get_subreddit_info, get_trending_subreddits, get_subreddit_stats

2. **Authenticated Mode** (user credentials included)
   - Requires: All read-only credentials + `REDDIT_USERNAME`, `REDDIT_PASSWORD`
   - Allows: All read-only operations + posting/commenting
   - Tools: All 8 tools

### Data Flow Example

```
User Query: "Analyze u/spez's Reddit activity"
    ↓
Claude Desktop calls MCP tool: get_user_info("spez")
    ↓
server.py receives request
    ↓
Validates reddit client exists
    ↓
PRAW calls: reddit.redditor("spez")
    ↓
Fetches: karma, creation date, mod status, etc.
    ↓
_format_user_info() formats data
    ↓
_analyze_user_activity() generates insights
    ↓
_get_user_recommendations() suggests actions
    ↓
Returns formatted string to Claude Desktop
    ↓
Claude presents analysis to user
```

---

## Development Workflows

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/Arindam200/reddit-mcp.git
cd reddit-mcp

# Ensure Python 3.10+ is installed
python --version  # Should be >=3.10

# Install uv if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install dependencies
uv sync

# Copy environment template
cp .env.example .env

# Edit .env with your Reddit credentials
# Get credentials from: https://www.reddit.com/prefs/apps
```

### Running the Server Locally

```bash
# Direct execution
uv run server.py

# Or with specific Python version
uv run --python 3.10 server.py
```

### Testing with MCP Clients

**Claude Desktop Configuration:**
```json
{
  "mcpServers": {
    "reddit": {
      "command": "/path/to/uv",
      "args": ["--directory", "/path/to/reddit-mcp", "run", "server.py"],
      "env": {
        "REDDIT_CLIENT_ID": "your_id",
        "REDDIT_CLIENT_SECRET": "your_secret",
        "REDDIT_USERNAME": "your_username",
        "REDDIT_PASSWORD": "your_password"
      }
    }
  }
}
```

Location: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS)

### Git Workflow

```bash
# Current branch follows pattern: claude/document-repo-status-*
git status

# Make changes
# ... edit files ...

# Commit with descriptive messages
git add .
git commit -m "feat: Add comprehensive project documentation

- Create UPDATES.md with project status
- Create CLAUDE.md for AI assistant guidance
- Document architecture and workflows"

# Push to branch (with retry on network errors)
git push -u origin claude/document-repo-status-013ADZ5x5AFQ2z85bbhcbLhh
```

---

## Key Conventions

### Code Style

1. **Type Hints**
   - All functions use type hints
   - Example: `def get_user_info(username: str) -> str:`

2. **Naming Conventions**
   - Helper functions: Prefix with `_` (e.g., `_format_timestamp`)
   - MCP tools: Lowercase with underscores (e.g., `get_user_info`)
   - Constants: UPPERCASE (e.g., `REDDIT_CLIENT_ID`)

3. **Docstrings**
   - Helper functions have docstrings
   - Format:
     ```python
     def function_name(param: type) -> return_type:
         """Brief description.

         Args:
             param (type): Description

         Returns:
             return_type: Description
         """
     ```

4. **Error Handling**
   - Use try-except blocks around PRAW calls
   - Log errors with `logger.error()`
   - Return user-friendly error messages
   - Example:
     ```python
     try:
         user = reddit.redditor(username)
         # ... process user ...
     except Exception as e:
         logger.error(f"Error fetching user {username}: {e}")
         return f"Error: Unable to fetch user information for u/{username}"
     ```

5. **String Formatting**
   - Use f-strings for formatting
   - Use `:,` for number formatting (e.g., `{subscribers:,}`)
   - Use `:.1f` for percentages (e.g., `{ratio * 100:.1f}%`)

### Output Formatting

MCP tool outputs follow this pattern:

```
• Field Name: Value
• Stats:
  - Metric 1: Value
  - Metric 2: Value
• Section:
  - Detail

📊 Analysis Title:
  - Insight 1
  - Insight 2

💡 Recommendations:
  - Recommendation 1
  - Recommendation 2
```

**Emojis Used:**
- 📊 - Analysis sections
- 💡 - Recommendations
- 📈 - Engagement analysis
- 🎯 - Timing/targeting advice
- 🔍 - Community analysis
- 📱 - Engagement tips

### Environment Variables

Required variables in `.env`:
```bash
REDDIT_CLIENT_ID=xxx          # Always required
REDDIT_CLIENT_SECRET=xxx      # Always required
REDDIT_USER_AGENT=xxx         # Optional (has default)
REDDIT_USERNAME=xxx           # Required for auth operations
REDDIT_PASSWORD=xxx           # Required for auth operations
```

Access in code:
```python
from os import getenv
client_id = getenv("REDDIT_CLIENT_ID")
```

---

## Testing Guidelines

### Current State
⚠️ **NO TESTING INFRASTRUCTURE EXISTS YET**

### Future Testing Structure

When implementing tests, use this structure:

```
tests/
├── __init__.py
├── conftest.py              # Pytest fixtures
├── test_formatters.py       # Test formatting functions
├── test_analyzers.py        # Test analysis functions
├── test_recommendations.py  # Test recommendation functions
├── test_validators.py       # Test validation functions
├── test_tools.py            # Test MCP tools (integration)
└── mocks/
    ├── __init__.py
    └── reddit_responses.py  # Mock PRAW responses
```

### Testing Best Practices

1. **Unit Tests**
   - Test helper functions in isolation
   - Mock PRAW responses
   - Example:
     ```python
     def test_format_timestamp():
         timestamp = 1609459200.0  # 2021-01-01 00:00:00
         result = _format_timestamp(timestamp)
         assert "2021-01-01" in result
     ```

2. **Integration Tests**
   - Test MCP tools with mocked Reddit client
   - Verify error handling
   - Test both success and failure paths

3. **Mocking PRAW**
   ```python
   from unittest.mock import Mock, patch

   @patch('server.reddit')
   def test_get_user_info(mock_reddit):
       mock_user = Mock()
       mock_user.name = "testuser"
       mock_user.comment_karma = 1000
       mock_reddit.redditor.return_value = mock_user

       result = get_user_info("testuser")
       assert "testuser" in result
   ```

### Running Tests (Future)

```bash
# Install dev dependencies
uv pip install pytest pytest-cov pytest-mock

# Run all tests
pytest

# Run with coverage
pytest --cov=server --cov-report=html

# Run specific test file
pytest tests/test_formatters.py

# Run specific test
pytest tests/test_formatters.py::test_format_timestamp
```

---

## Common Tasks

### Adding a New MCP Tool

1. **Define the function in server.py** (around line 367+)

```python
@mcp.tool()
def new_tool_name(param1: str, param2: int = 10) -> str:
    """Tool description that appears in MCP client.

    Args:
        param1: Description of param1
        param2: Description of param2 (default: 10)

    Returns:
        Formatted string with results
    """
    if not reddit:
        return "Error: Reddit client not initialized"

    try:
        # Your logic here
        # Use PRAW to fetch data
        result = reddit.some_method(param1)

        # Format the result
        formatted = f"""
        • Field: {result.field}
        • Stats:
          - Metric: {result.metric:,}
        """

        return formatted
    except Exception as e:
        logger.error(f"Error in new_tool_name: {e}")
        return f"Error: {str(e)}"
```

2. **Add helper functions if needed** (lines 54-366)

3. **Update README.md** with the new tool in "Available Tools" section

4. **Test manually** with Claude Desktop or Cursor

### Adding a Helper Function

Place in appropriate section (lines 54-366):

```python
def _your_helper_function(param: type) -> return_type:
    """Brief description.

    Args:
        param (type): Description

    Returns:
        return_type: Description
    """
    # Implementation
    return result
```

### Modifying Analysis Logic

Analysis functions are in lines ~69-140. Example:

```python
def _analyze_user_activity(karma_ratio: float, is_mod: bool, account_age_days: float) -> str:
    """Generate insights about user's Reddit activity."""
    insights = []

    # Add your analysis logic
    if karma_ratio > 5:
        insights.append("Your insight here")

    return "\n  - ".join(insights)
```

### Updating Dependencies

```bash
# Add new dependency
uv add package-name

# Add dev dependency
uv add --dev package-name

# Update all dependencies
uv lock --upgrade

# Sync environment with lock file
uv sync
```

---

## Troubleshooting

### Common Issues

#### 1. "Reddit client not initialized"

**Cause:** Missing or invalid Reddit credentials

**Solution:**
- Check `.env` file has `REDDIT_CLIENT_ID` and `REDDIT_CLIENT_SECRET`
- Verify credentials at https://www.reddit.com/prefs/apps
- Check logs for specific initialization errors

#### 2. "User not authenticated for this operation"

**Cause:** Attempting authenticated operation without user credentials

**Solution:**
- Add `REDDIT_USERNAME` and `REDDIT_PASSWORD` to `.env`
- Ensure credentials are correct
- Use read-only tools instead if auth not needed

#### 3. PRAW Exceptions

**Common PRAW Errors:**
- `prawcore.exceptions.NotFound` - Resource doesn't exist
- `prawcore.exceptions.Forbidden` - Access denied (private subreddit, banned user)
- `prawcore.exceptions.TooManyRequests` - Rate limited

**Handling:**
```python
from prawcore.exceptions import NotFound, Forbidden, TooManyRequests

try:
    submission = reddit.submission(id=post_id)
except NotFound:
    return "Error: Post not found"
except Forbidden:
    return "Error: Access denied to this resource"
except TooManyRequests:
    return "Error: Rate limited. Please try again later"
```

#### 4. MCP Server Not Showing in Claude Desktop

**Solution:**
- Check config file location: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Verify JSON syntax is valid
- Restart Claude Desktop completely
- Check Claude Desktop logs for errors

#### 5. Type Errors

**Cause:** Missing or incorrect type hints

**Solution:**
- Run type checker: `mypy server.py` (if installed)
- Add explicit type hints
- Import types: `from typing import Dict, List, Optional`

---

## Important Context

### Design Decisions

1. **Single File Architecture**
   - **Why:** Simplicity for initial release, easy to understand
   - **Trade-off:** Will need modularization as features grow
   - **Future:** Plan to split into modules when >1000 lines

2. **AI-Enhanced Analysis**
   - **Why:** Differentiate from raw API access, add value
   - **Implementation:** Separate analysis functions for flexibility
   - **Customization:** Analysis thresholds are hardcoded but could become configurable

3. **Dual Authentication Modes**
   - **Why:** Support both read-only and interactive use cases
   - **Implementation:** Check for username/password at initialization
   - **Fallback:** Gracefully degrade to read-only if credentials missing

4. **FastMCP Framework**
   - **Why:** Official MCP implementation, well-maintained
   - **Benefits:** Built-in validation, error handling, protocol compliance
   - **Dependency:** Ties project to MCP ecosystem

### Known Limitations

1. **No Caching**
   - Every request hits Reddit API
   - Could exceed rate limits with heavy use
   - Future: Add caching layer

2. **Synchronous Operations**
   - All PRAW calls are blocking
   - Could be slow for multi-item requests
   - Future: Consider async/await pattern

3. **Limited Error Recovery**
   - No retry logic for transient failures
   - No rate limit backoff
   - Future: Add exponential backoff

4. **Hardcoded Thresholds**
   - Analysis functions use magic numbers
   - Examples: karma_ratio > 5, score > 1000
   - Future: Make configurable

5. **No Test Coverage**
   - Highest priority technical debt
   - Refactoring is risky without tests
   - Future: Immediate priority (see UPDATES.md)

### Security Considerations

1. **Credential Storage**
   - Stored in environment variables (standard practice)
   - Never committed to git (in .gitignore)
   - Transmitted over HTTPS to Reddit

2. **API Credentials in MCP Config**
   - Stored in plaintext in config files
   - Protected by OS file permissions
   - Acceptable for local development

3. **User Input Validation**
   - Limited validation of tool parameters
   - PRAW provides some protection
   - Future: Add explicit validation

### Performance Characteristics

- **Cold start:** ~1-2 seconds (Reddit client initialization)
- **User info fetch:** ~0.5-1 second
- **Post fetch:** ~1-3 seconds (depending on limit)
- **Subreddit stats:** ~1-2 seconds
- **Post creation:** ~1-2 seconds + Reddit processing

### Dependencies

**Production:**
- `mcp[cli] >= 1.6.0` - MCP server framework
- `praw` - Reddit API wrapper (no version pinned, uses latest)

**Transitive (from uv.lock):**
- `anyio`, `certifi`, `charset-normalizer` - HTTP/async
- `pydantic`, `annotated-types` - Data validation
- `typing-extensions` - Type hints
- `websockets` - MCP protocol transport

### Future Architecture

When modularizing (at ~1000+ lines), suggested structure:

```
reddit_mcp/
├── __init__.py
├── server.py              # Main MCP server, tool definitions only
├── client.py              # Reddit client initialization
├── formatters.py          # All _format_* functions
├── analyzers.py           # All _analyze_* functions
├── recommenders.py        # All _get_*_recommendations functions
├── validators.py          # All _check_* functions
└── constants.py           # Configuration constants

tests/
├── __init__.py
├── conftest.py
├── test_formatters.py
├── test_analyzers.py
├── test_recommenders.py
├── test_validators.py
└── test_tools.py
```

---

## Development Priorities

Based on UPDATES.md analysis:

### Immediate (This Week)
1. ⭐ **Add testing infrastructure** - Critical for code quality
2. 🔧 **Implement missing read features** - get_comments, search_reddit, get_user_history
3. 🛡️ **Improve error handling** - Specific PRAW exceptions, rate limiting

### Short-term (This Month)
4. 📦 **Modularize codebase** - Split into logical modules
5. 🔨 **Add dev tools** - pytest, ruff/black, mypy, pre-commit hooks
6. 📚 **Expand documentation** - API reference, troubleshooting, CHANGELOG

### Long-term (Next Quarter)
7. ✨ **Feature expansion** - Voting, saving, advanced search
8. 🤝 **Community building** - CI/CD, contribution guidelines, templates
9. ⚡ **Performance** - Caching, optimization, rate limiting

---

## Quick Reference

### File Locations
- Main code: `/home/user/reddit-mcp/server.py`
- Config: `/home/user/reddit-mcp/pyproject.toml`
- Docs: `/home/user/reddit-mcp/README.md`
- Status: `/home/user/reddit-mcp/UPDATES.md`

### Key Functions
- Reddit client: `get_reddit_client()` (line 18)
- User formatting: `_format_user_info()` (line 141)
- User analysis: `_analyze_user_activity()` (line 69)
- Post formatting: `_format_post()` (line 168)

### MCP Tools (Lines 367-663)
1. `get_user_info` - User analysis
2. `get_top_posts` - Post fetching
3. `get_subreddit_info` - Basic subreddit info
4. `get_trending_subreddits` - Trending discovery
5. `get_subreddit_stats` - Detailed subreddit stats
6. `create_post` - Post creation (auth)
7. `reply_to_post` - Post replies (auth)
8. `reply_to_comment` - Comment replies (auth)

### Useful Commands
```bash
# Run server
uv run server.py

# Update dependencies
uv lock --upgrade && uv sync

# Check git status
git status

# Push changes (with retry pattern)
git push -u origin <branch-name>
```

---

## Contributing

When contributing code:

1. ✅ Follow existing code style (type hints, docstrings, naming)
2. ✅ Add helper functions in appropriate sections
3. ✅ Update README.md for user-facing changes
4. ✅ Log errors with `logger.error()`
5. ✅ Handle PRAW exceptions gracefully
6. ✅ Return user-friendly error messages
7. ⚠️ Consider adding tests (when framework exists)
8. ⚠️ Update this CLAUDE.md for structural changes

---

## Additional Resources

- **MCP Documentation:** https://modelcontextprotocol.io/
- **PRAW Documentation:** https://praw.readthedocs.io/
- **FastMCP GitHub:** https://github.com/jlowin/fastmcp
- **Reddit API:** https://www.reddit.com/dev/api/
- **uv Package Manager:** https://github.com/astral-sh/uv

---

**This guide is maintained for AI assistants working on the reddit-mcp codebase. Update it whenever making structural changes or establishing new conventions.**

Last updated: 2025-11-17
