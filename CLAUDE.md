# CLAUDE.md - AI Assistant Guide for Reddit MCP Server

**Last Updated:** 2025-11-17
**Version:** 0.1.0
**Target Audience:** AI Assistants (Claude, Cursor, etc.) working with this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflows](#development-workflows)
4. [Key Conventions](#key-conventions)
5. [Common Tasks](#common-tasks)
6. [Testing Strategy](#testing-strategy)
7. [Deployment & Configuration](#deployment--configuration)
8. [Troubleshooting](#troubleshooting)
9. [Contributing Guidelines](#contributing-guidelines)

---

## Project Overview

### What This Project Does

Reddit MCP Server is a **Model Context Protocol (MCP) server** that bridges AI assistants with Reddit's API. It provides:

- **7 MCP tools** for Reddit interaction
- **AI-driven analytics** for engagement optimization
- **Two-tier authentication** (read-only & full access)
- **Rich formatted outputs** with emojis and bullet points

### Key Value Proposition

Transforms raw Reddit API data into actionable intelligence with strategic recommendations, timing optimization, and community insights.

### Technology Stack

```yaml
Language: Python 3.10+
Framework: FastMCP (Model Context Protocol)
Reddit API: PRAW (Python Reddit API Wrapper)
Package Manager: UV (modern Python package manager)
Key Dependencies:
  - Pydantic (validation)
  - HTTPX (async HTTP)
  - Rich (terminal formatting)
  - Typer (CLI)
```

### Project Maturity

- **Status:** Early development, production-ready core
- **Test Coverage:** 0% (needs attention)
- **Documentation:** Good (README comprehensive)
- **Architecture:** Monolithic (needs refactoring)

---

## Codebase Structure

### Current Structure (Flat)

```
reddit-mcp/
├── server.py              # 664 lines - ALL implementation
├── README.md              # User-facing documentation
├── pyproject.toml         # Project configuration
├── uv.lock                # Locked dependencies
├── .env.example           # Environment template
├── .python-version        # Python 3.10
├── .gitignore             # Standard Python ignores
├── LICENSE                # MIT License
└── Demo.png               # Screenshot
```

### Logical Code Organization (within server.py)

```python
# Lines 1-52: Imports & Initialization
- Imports: logging, os, typing, FastMCP, PRAW, datetime, time
- Logger setup
- MCP server initialization
- Reddit client factory function
- Global reddit client instance

# Lines 54-68: Utility Functions
- _format_timestamp(): Unix timestamp → human-readable

# Lines 69-139: Analysis Functions (AI Logic)
- _analyze_user_activity(): User engagement patterns
- _analyze_post_engagement(): Post performance metrics
- _analyze_subreddit_health(): Community health indicators
- _analyze_comment_impact(): Comment effectiveness

# Lines 141-233: Formatting Functions (Output)
- _format_user_info(): User profile with insights
- _format_post(): Post with engagement analysis
- _format_subreddit(): Subreddit with health metrics
- _format_comment(): Comment with impact analysis

# Lines 234-283: Recommendation Functions (Strategy)
- _get_user_recommendations(): Personalized tips
- _get_best_engagement_time(): Timing optimization
- _get_subreddit_engagement_tips(): Community-specific advice

# Lines 285-326: Helper Functions (Validation)
- _check_post_exists(): Verify post accessibility
- _check_user_auth(): Verify user credentials

# Lines 367-467: Read-Only MCP Tools (4 tools)
- @mcp.tool() get_user_info()
- @mcp.tool() get_top_posts()
- @mcp.tool() get_subreddit_info()
- @mcp.tool() get_trending_subreddits()
- @mcp.tool() get_subreddit_stats()

# Lines 490-661: Authenticated MCP Tools (3 tools)
- @mcp.tool() create_post()
- @mcp.tool() reply_to_post()
- @mcp.tool() reply_to_comment()

# Lines 663-664: Entry Point
- if __name__ == "__main__": mcp.run()
```

### Planned Structure (Modular)

**Note:** This is the target architecture. When refactoring, follow this structure:

```
src/reddit_mcp/
├── __init__.py                 # Package initialization
├── server.py                   # Entry point (minimal, <50 lines)
├── client.py                   # Reddit API client wrapper
├── config.py                   # Configuration management
│
├── analytics/                  # AI-driven analysis logic
│   ├── __init__.py
│   ├── user.py                 # User activity analysis
│   ├── post.py                 # Post engagement analysis
│   ├── subreddit.py            # Community health analysis
│   └── comment.py              # Comment impact analysis
│
├── formatters/                 # Output formatting
│   ├── __init__.py
│   ├── user.py                 # User profile formatting
│   ├── post.py                 # Post formatting
│   ├── subreddit.py            # Subreddit formatting
│   └── comment.py              # Comment formatting
│
├── recommendations/            # Strategic recommendations
│   ├── __init__.py
│   ├── user.py                 # User engagement tips
│   ├── timing.py               # Posting time optimization
│   └── subreddit.py            # Community-specific advice
│
├── tools/                      # MCP tool definitions
│   ├── __init__.py
│   ├── read_only.py            # get_user_info, get_top_posts, etc.
│   └── authenticated.py        # create_post, reply_to_post, etc.
│
└── utils/                      # Shared utilities
    ├── __init__.py
    ├── time.py                 # Time/timestamp utilities
    ├── validation.py           # Input validation
    └── errors.py               # Custom exceptions

tests/
├── __init__.py
├── conftest.py                 # Pytest fixtures
├── unit/                       # Unit tests
│   ├── test_analytics.py
│   ├── test_formatters.py
│   ├── test_recommendations.py
│   └── test_tools.py
└── integration/                # Integration tests
    ├── test_reddit_api.py
    └── test_mcp_server.py
```

---

## Development Workflows

### Setting Up Development Environment

```bash
# 1. Clone repository
git clone https://github.com/Arindam200/reddit-mcp.git
cd reddit-mcp

# 2. Install UV (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 3. Install dependencies
uv sync

# 4. Set up environment variables
cp .env.example .env
# Edit .env with your Reddit API credentials

# 5. Run the server
uv run server.py
```

### Reddit API Credentials Setup

```bash
# Get credentials from: https://www.reddit.com/prefs/apps

# Create a "script" application
# Copy client_id (under app name)
# Copy client_secret (shown as "secret")

# Add to .env:
REDDIT_CLIENT_ID=your_client_id_here
REDDIT_CLIENT_SECRET=your_client_secret_here

# For read-only access, that's all you need!

# For posting/commenting, add:
REDDIT_USERNAME=your_reddit_username
REDDIT_PASSWORD=your_reddit_password
```

### Adding a New MCP Tool

**When creating a new tool, follow these steps:**

1. **Define the function** with proper type hints
2. **Add @mcp.tool() decorator**
3. **Write comprehensive docstring** (Args, Returns, Raises)
4. **Implement validation logic** (check auth if needed)
5. **Add error handling** (try/except with logging)
6. **Return structured data** (Dict with "result" or specific keys)
7. **Update README.md** with tool description
8. **Write tests** (unit + integration)

**Template:**

```python
@mcp.tool()
def new_tool_name(param1: str, param2: int = 10) -> Dict:
    """Brief description of what this tool does.

    Args:
        param1 (str): Description of param1
        param2 (int): Description of param2, defaults to 10

    Returns:
        Dict: Description of return value structure

    Raises:
        Exception: When to raise exceptions
    """
    # 1. Validate Reddit client is initialized
    if not reddit:
        raise Exception("Reddit client not initialized")

    # 2. Check authentication if needed
    if tool_requires_auth:
        if not _check_user_auth():
            raise Exception("User authentication required")

    # 3. Validate inputs
    if not param1:
        raise ValueError("param1 cannot be empty")

    try:
        # 4. Log the operation
        logger.info(f"Executing new_tool_name with {param1}")

        # 5. Call Reddit API via PRAW
        result = reddit.some_api_call(param1, limit=param2)

        # 6. Format the output
        formatted = _format_result(result)

        # 7. Return structured data
        return {"result": formatted}

    except Exception as e:
        # 8. Log error and re-raise
        logger.error(f"Error in new_tool_name: {e}")
        raise
```

### Adding AI Analytics

**When adding new analytics functions:**

1. **Name convention:** `_analyze_<subject>()` (private function)
2. **Return type:** `str` (formatted insights with newlines)
3. **Use bullet points:** Separate insights with `\n  - `
4. **Be specific:** Provide actionable insights, not generic statements
5. **Use thresholds:** Define clear criteria for each insight
6. **Handle edge cases:** Return meaningful text even with minimal data

**Template:**

```python
def _analyze_new_metric(metric_value: float, context: str) -> str:
    """Generate insights about a specific metric.

    Args:
        metric_value (float): The metric to analyze
        context (str): Context for interpreting the metric

    Returns:
        str: Formatted insights separated by newlines
    """
    insights = []

    # Apply thresholds and generate insights
    if metric_value > 1000:
        insights.append("Exceptional performance in this category")
    elif metric_value > 100:
        insights.append("Strong showing, above average")
    elif metric_value < 10:
        insights.append("Could use improvement in this area")

    # Context-specific analysis
    if context == "new_user" and metric_value > 50:
        insights.append("Impressive for a new account")

    # Always return something useful
    if not insights:
        insights.append("Performance within normal range")

    return "\n  - ".join(insights)
```

### Adding Formatting Functions

**When creating new formatters:**

1. **Name convention:** `_format_<object>()` (private function)
2. **Input:** PRAW object (Redditor, Submission, Subreddit, Comment)
3. **Return type:** `str` (formatted multiline string)
4. **Structure:** Use bullet points (•), emojis, sections
5. **Include:** Metadata, stats, links, analytics, recommendations
6. **Keep consistent:** Follow existing formatting style

**Template:**

```python
def _format_new_object(obj: praw.models.Object) -> str:
    """Format object information with AI-driven insights.

    Args:
        obj (praw.models.Object): The PRAW object to format

    Returns:
        str: Formatted string with bullet points and emojis
    """
    # Extract flags/metadata
    flags = []
    if obj.some_flag: flags.append("Flag Name")

    # Calculate metrics
    age_days = (time.time() - obj.created_utc) / (24 * 3600)

    # Build formatted output
    return f"""
        • Primary Info: {obj.name}
        • Stats:
        - Metric 1: {obj.metric1:,}
        - Metric 2: {obj.metric2:,}
        • Metadata:
        - Created: {_format_timestamp(obj.created_utc)}
        - Flags: {', '.join(flags) if flags else 'None'}
        • Links:
        - URL: https://reddit.com{obj.permalink}

        📊 Analysis:
        - {_analyze_object(obj)}

        💡 Recommendations:
        - {_get_object_recommendations(obj)}
        """
```

---

## Key Conventions

### Code Style

#### Python Style Guide
- **PEP 8 compliance:** Follow Python's official style guide
- **Line length:** Max 100 characters (not strict, but preferred)
- **Indentation:** 4 spaces (no tabs)
- **Quotes:** Double quotes for strings (existing convention)
- **Imports:** Group by stdlib, third-party, local (separated by blank lines)

#### Naming Conventions
```python
# Variables and functions: snake_case
user_info = get_user_info(username)

# Constants: UPPER_SNAKE_CASE
REDDIT_CLIENT_ID = getenv("REDDIT_CLIENT_ID")

# Classes: PascalCase (when adding classes)
class RedditClient:
    pass

# Private functions: leading underscore
def _format_timestamp(ts: float) -> str:
    pass

# MCP tools: snake_case (public API)
@mcp.tool()
def get_user_info(username: str) -> Dict:
    pass
```

#### Type Hints
```python
# Always use type hints on:
# 1. MCP tool signatures (required)
# 2. Helper functions (encouraged)
# 3. Analysis functions (encouraged)

from typing import Dict, List, Optional

def get_user_info(username: str) -> Dict:
    pass

def _analyze_user(karma: int, age: float) -> str:
    pass

def get_posts(limit: Optional[int] = None) -> List[Dict]:
    pass
```

### Logging Conventions

```python
import logging
logger = logging.getLogger(__name__)

# Log levels:
# - DEBUG: Detailed diagnostic info
# - INFO: General operational events
# - WARNING: Unexpected but handled situations
# - ERROR: Errors that need attention

# Good logging examples:
logger.info(f"Getting info for u/{username}")
logger.info(f"Creating post in r/{subreddit}")
logger.error(f"Error getting user info: {e}")
logger.warning(f"Rate limit approaching: {remaining} requests left")

# Don't log:
# - Sensitive data (passwords, tokens)
# - Excessive detail in production
# - Every function call (too noisy)
```

### Error Handling

```python
# Pattern 1: Validate early, fail fast
if not reddit:
    raise Exception("Reddit client not initialized")

if not _check_user_auth():
    raise Exception("User authentication required")

# Pattern 2: Log and re-raise
try:
    result = reddit.api_call()
except Exception as e:
    logger.error(f"Error in operation: {e}")
    raise  # Re-raise to let MCP handle it

# Pattern 3: Custom error messages
if not _check_post_exists(post_id):
    raise ValueError(f"Post with ID {post_id} does not exist")

# Don't: Catch and ignore errors silently
# Don't: Return None on error (raise instead)
# Don't: Use bare except (catch specific exceptions)
```

### Return Value Conventions

```python
# MCP tools MUST return Dict
@mcp.tool()
def get_user_info(username: str) -> Dict:
    return {"result": formatted_string}

# Multiple values: use descriptive keys
@mcp.tool()
def reply_to_post(post_id: str, content: str) -> Dict:
    return {
        "reply": formatted_reply,
        "parent_post": formatted_post,
        "metadata": {"created_at": timestamp}
    }

# Don't return: raw PRAW objects, None, or plain strings
# Always return: structured Dict with meaningful keys
```

### Documentation Standards

```python
# MCP tool docstrings (required):
@mcp.tool()
def get_user_info(username: str) -> Dict:
    """Get information about a Reddit user.

    Args:
        username (str): The username of the Reddit user to get info for

    Returns:
        Dict: Formatted user information as bullet points
    """
    pass

# Helper function docstrings (encouraged):
def _format_timestamp(timestamp: float) -> str:
    """Convert Unix timestamp to human readable format.

    Args:
        timestamp (float): Unix timestamp

    Returns:
        str: Formatted date string (YYYY-MM-DD HH:MM:SS UTC)
    """
    pass

# Complex logic: add inline comments
# Good: Explain WHY, not WHAT
if karma_ratio > 5:
    # Users with high comment/post ratio tend to be engaged discussants
    insights.append("Primarily a commenter...")

# Bad: Explain obvious code
# Check if karma ratio is greater than 5
if karma_ratio > 5:
    ...
```

---

## Common Tasks

### Task 1: Fix a Bug

```bash
# 1. Understand the issue
# - Read error logs
# - Reproduce the bug locally
# - Identify the root cause

# 2. Write a failing test
# tests/unit/test_tools.py
def test_get_user_info_with_invalid_username():
    with pytest.raises(Exception):
        get_user_info("nonexistent_user_12345")

# 3. Fix the bug in server.py
# Add proper error handling

# 4. Verify the fix
uv run pytest tests/unit/test_tools.py::test_get_user_info_with_invalid_username

# 5. Run all tests
uv run pytest

# 6. Update CHANGELOG.md (when created)
## [Unreleased]
### Fixed
- Fixed error handling for invalid usernames in get_user_info()

# 7. Commit with clear message
git add server.py tests/unit/test_tools.py
git commit -m "fix: handle invalid usernames in get_user_info

- Add proper exception handling
- Add test case for invalid username
- Improve error message clarity"
```

### Task 2: Add a New Feature

```bash
# Example: Add search functionality

# 1. Plan the feature (update UPDATES.md or create issue)
# - Define scope
# - Identify dependencies
# - Design API

# 2. Write tests first (TDD approach)
# tests/unit/test_tools.py
def test_search_posts():
    result = search_posts("python", subreddit="learnpython", limit=5)
    assert "result" in result
    assert len(result["results"]) <= 5

# 3. Implement the feature
@mcp.tool()
def search_posts(query: str, subreddit: Optional[str] = None, limit: int = 10) -> Dict:
    """Search for posts matching a query.

    Args:
        query (str): Search query
        subreddit (Optional[str]): Limit search to specific subreddit
        limit (int): Number of results to return

    Returns:
        Dict: Search results with posts
    """
    if not reddit:
        raise Exception("Reddit client not initialized")

    try:
        logger.info(f"Searching for '{query}' in r/{subreddit or 'all'}")

        if subreddit:
            results = reddit.subreddit(subreddit).search(query, limit=limit)
        else:
            results = reddit.subreddit("all").search(query, limit=limit)

        formatted = [_format_post(post) for post in results]

        return {
            "query": query,
            "results": formatted,
            "count": len(formatted)
        }
    except Exception as e:
        logger.error(f"Error searching posts: {e}")
        raise

# 4. Update README.md
# Add search_posts to the list of available tools

# 5. Test manually
uv run server.py
# Test through Claude Desktop or Cursor

# 6. Commit
git add server.py tests/unit/test_tools.py README.md
git commit -m "feat: add search_posts tool

- Implement search functionality for posts
- Support subreddit-specific and global search
- Add tests and documentation"
```

### Task 3: Refactor Code

```bash
# Example: Extract analytics functions to separate module

# 1. Create new module
mkdir -p src/reddit_mcp/analytics
touch src/reddit_mcp/analytics/__init__.py
touch src/reddit_mcp/analytics/user.py

# 2. Move functions to new module
# src/reddit_mcp/analytics/user.py
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    import praw

def analyze_user_activity(karma_ratio: float, is_mod: bool, account_age_days: float) -> str:
    """Generate insights about user's Reddit activity and engagement."""
    # ... copy implementation from server.py ...

def get_user_recommendations(karma_ratio: float, is_mod: bool, account_age_days: float) -> str:
    """Generate personalized recommendations for user engagement."""
    # ... copy implementation from server.py ...

# 3. Update server.py to import from new module
from reddit_mcp.analytics.user import analyze_user_activity, get_user_recommendations

# 4. Run tests to ensure nothing broke
uv run pytest

# 5. Verify functionality manually
uv run server.py

# 6. Update pyproject.toml if needed
[tool.setuptools.packages.find]
where = ["src"]

# 7. Commit
git add src/reddit_mcp/analytics/ server.py
git commit -m "refactor: extract user analytics to separate module

- Move user analysis functions to analytics/user.py
- Improve code organization and maintainability
- No functional changes, all tests pass"
```

### Task 4: Update Dependencies

```bash
# 1. Check for outdated dependencies
uv pip list --outdated

# 2. Update specific dependency
uv add "praw>=7.8.0"

# 3. Update all dependencies (cautiously)
# Review changes in uv.lock

# 4. Run tests to ensure compatibility
uv run pytest

# 5. Test manually
uv run server.py

# 6. Commit lock file
git add pyproject.toml uv.lock
git commit -m "chore: update dependencies

- Update PRAW to 7.8.0
- Update FastMCP to latest
- All tests passing"
```

---

## Testing Strategy

### Testing Philosophy

**Current State:** No tests (0% coverage)
**Target State:** 90%+ coverage with unit and integration tests

### Test Structure (To Be Implemented)

```python
# tests/conftest.py - Shared fixtures
import pytest
from unittest.mock import Mock, MagicMock

@pytest.fixture
def mock_reddit():
    """Mock Reddit client for testing."""
    reddit = Mock()
    # Configure mock as needed
    return reddit

@pytest.fixture
def sample_user():
    """Sample Reddit user object."""
    user = Mock()
    user.name = "test_user"
    user.comment_karma = 1000
    user.link_karma = 500
    user.created_utc = 1609459200  # 2021-01-01
    user.is_mod = False
    user.is_gold = False
    user.is_employee = False
    return user

# tests/unit/test_analytics.py - Unit tests for analytics
def test_analyze_user_activity_commenter():
    """Test user activity analysis for heavy commenters."""
    result = _analyze_user_activity(karma_ratio=10.0, is_mod=False, account_age_days=365)
    assert "Primarily a commenter" in result

def test_analyze_user_activity_poster():
    """Test user activity analysis for heavy posters."""
    result = _analyze_user_activity(karma_ratio=0.1, is_mod=False, account_age_days=365)
    assert "Content creator" in result

def test_analyze_user_activity_moderator():
    """Test user activity analysis for moderators."""
    result = _analyze_user_activity(karma_ratio=1.0, is_mod=True, account_age_days=1000)
    assert "Community leader" in result

# tests/unit/test_tools.py - Unit tests for MCP tools
def test_get_user_info_success(mock_reddit, sample_user):
    """Test successful user info retrieval."""
    mock_reddit.redditor.return_value = sample_user

    # Monkey-patch the global reddit client
    import server
    server.reddit = mock_reddit

    result = server.get_user_info("test_user")

    assert "result" in result
    assert "test_user" in result["result"]
    mock_reddit.redditor.assert_called_once_with("test_user")

def test_get_user_info_no_client():
    """Test error when Reddit client not initialized."""
    import server
    server.reddit = None

    with pytest.raises(Exception, match="Reddit client not initialized"):
        server.get_user_info("test_user")

# tests/integration/test_reddit_api.py - Integration tests
@pytest.mark.integration
def test_get_real_user_info():
    """Test getting real user info from Reddit API.

    Requires: Valid Reddit API credentials in environment.
    """
    result = get_user_info("spez")  # Reddit CEO, public profile
    assert "result" in result
    assert "spez" in result["result"]
```

### Running Tests

```bash
# Install test dependencies
uv add --dev pytest pytest-cov pytest-mock

# Run all tests
uv run pytest

# Run with coverage
uv run pytest --cov=server --cov-report=html

# Run specific test file
uv run pytest tests/unit/test_tools.py

# Run specific test
uv run pytest tests/unit/test_tools.py::test_get_user_info_success

# Run with verbose output
uv run pytest -v

# Run integration tests only (when implemented)
uv run pytest -m integration
```

---

## Deployment & Configuration

### Local Development

```bash
# Standard local development setup
cp .env.example .env
# Edit .env with credentials
uv sync
uv run server.py
```

### Claude Desktop Integration

```json
// ~/Library/Application Support/Claude/claude_desktop_config.json
{
  "mcpServers": {
    "reddit": {
      "command": "/path/to/uv",
      "args": [
        "--directory",
        "/path/to/reddit-mcp",
        "run",
        "server.py"
      ],
      "env": {
        "REDDIT_CLIENT_ID": "your_client_id",
        "REDDIT_CLIENT_SECRET": "your_client_secret",
        "REDDIT_USERNAME": "your_username",
        "REDDIT_PASSWORD": "your_password"
      }
    }
  }
}
```

### Cursor IDE Integration

```json
// ~/.cursor/mcp.json
{
  "mcpServers": {
    "reddit": {
      "command": "/path/to/uv",
      "args": [
        "--directory",
        "/path/to/reddit-mcp",
        "run",
        "server.py"
      ],
      "env": {
        "REDDIT_CLIENT_ID": "your_client_id",
        "REDDIT_CLIENT_SECRET": "your_client_secret"
      }
    }
  }
}
```

### Environment Variables

```bash
# Required for all operations
REDDIT_CLIENT_ID=<reddit_app_client_id>
REDDIT_CLIENT_SECRET=<reddit_app_client_secret>

# Optional
REDDIT_USER_AGENT=RedditMCPServer/1.0  # Defaults to "RedditMCPServer v1.0"

# Required for posting/commenting
REDDIT_USERNAME=<your_reddit_username>
REDDIT_PASSWORD=<your_reddit_password>
```

---

## Troubleshooting

### Common Issues

#### Issue 1: "Reddit client not initialized"

**Symptom:** Error when calling any tool
**Cause:** Missing or invalid Reddit API credentials

**Solution:**
```bash
# Check environment variables
echo $REDDIT_CLIENT_ID
echo $REDDIT_CLIENT_SECRET

# Verify credentials at https://www.reddit.com/prefs/apps
# Ensure .env file exists and is loaded
# Restart the MCP server
```

#### Issue 2: "User authentication required"

**Symptom:** Error when trying to create posts or reply
**Cause:** Missing username/password credentials

**Solution:**
```bash
# Add to .env or MCP config:
REDDIT_USERNAME=your_username
REDDIT_PASSWORD=your_password

# Verify credentials are correct
# Restart the MCP server
```

#### Issue 3: "Rate limit exceeded"

**Symptom:** 429 error or rate limit messages
**Cause:** Too many requests to Reddit API

**Solution:**
```bash
# Wait for rate limit to reset (usually 60 seconds)
# Implement rate limiting (TODO: not yet implemented)
# Consider caching responses (TODO: not yet implemented)
```

#### Issue 4: "Post with ID X does not exist"

**Symptom:** Error when trying to reply to a post
**Cause:** Invalid post ID or post was deleted

**Solution:**
```bash
# Verify post ID is correct
# Check if post exists: https://reddit.com/comments/{post_id}
# Ensure post hasn't been deleted or removed
```

### Debugging Tips

```python
# Enable verbose logging
import logging
logging.basicConfig(level=logging.DEBUG)

# Check Reddit client initialization
if reddit:
    print(f"Authenticated as: {reddit.user.me()}")
else:
    print("Reddit client not initialized")

# Test PRAW connection
import praw
test_reddit = praw.Reddit(
    client_id="your_id",
    client_secret="your_secret",
    user_agent="test"
)
print(test_reddit.read_only)  # Should be True
```

---

## Contributing Guidelines

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
# Format: <type>(<scope>): <subject>

# Types:
feat:     # New feature
fix:      # Bug fix
docs:     # Documentation changes
style:    # Code style changes (formatting, no logic change)
refactor: # Code refactoring (no feature change)
test:     # Adding or updating tests
chore:    # Maintenance tasks (dependencies, build, etc.)

# Examples:
git commit -m "feat: add search_posts tool"
git commit -m "fix: handle invalid usernames in get_user_info"
git commit -m "docs: update README with new tools"
git commit -m "refactor: extract analytics to separate module"
git commit -m "test: add unit tests for user analytics"
git commit -m "chore: update dependencies"
```

### Pull Request Process

```markdown
1. Create a feature branch from main
   git checkout -b feat/search-functionality

2. Make your changes with clear commits

3. Write or update tests
   uv run pytest

4. Update documentation (README.md, CLAUDE.md, etc.)

5. Push and create pull request
   git push origin feat/search-functionality

6. Fill out PR template (when created)
   - Description of changes
   - Related issues
   - Testing performed
   - Screenshots (if UI changes)

7. Wait for review and address feedback
```

### Code Review Checklist

When reviewing code (or self-reviewing):

- [ ] Code follows PEP 8 style guide
- [ ] Type hints are present and correct
- [ ] Docstrings are comprehensive
- [ ] Error handling is appropriate
- [ ] Logging statements are helpful
- [ ] Tests are included and passing
- [ ] Documentation is updated
- [ ] No secrets or credentials in code
- [ ] Performance considerations addressed
- [ ] Security implications considered

---

## Quick Reference

### File Location Map

```
Configuration:     pyproject.toml, .env.example
Main Code:         server.py (all 664 lines)
Documentation:     README.md, CLAUDE.md, UPDATES.md
Dependencies:      uv.lock
License:           LICENSE (MIT)
Demo:              Demo.png
```

### Key Functions by Category

**MCP Tools (Public API):**
- `get_user_info(username)`
- `get_top_posts(subreddit, time_filter, limit)`
- `get_subreddit_info(subreddit_name)`
- `get_subreddit_stats(subreddit)`
- `get_trending_subreddits()`
- `create_post(subreddit, title, content, flair, is_self)`
- `reply_to_post(post_id, content, subreddit)`
- `reply_to_comment(comment_id, content, subreddit)`

**Analytics (Private):**
- `_analyze_user_activity(karma_ratio, is_mod, account_age_days)`
- `_analyze_post_engagement(score, ratio, num_comments)`
- `_analyze_subreddit_health(subscribers, active_users, age_days)`
- `_analyze_comment_impact(score, is_edited, is_op)`

**Formatting (Private):**
- `_format_user_info(user)`
- `_format_post(post)`
- `_format_subreddit(subreddit)`
- `_format_comment(comment)`
- `_format_timestamp(timestamp)`

**Recommendations (Private):**
- `_get_user_recommendations(karma_ratio, is_mod, account_age_days)`
- `_get_best_engagement_time(created_utc, score)`
- `_get_subreddit_engagement_tips(subreddit)`

**Helpers (Private):**
- `_check_post_exists(post_id)`
- `_check_user_auth()`
- `get_reddit_client()` (initialization)

### Essential Commands

```bash
# Development
uv sync                          # Install dependencies
uv run server.py                 # Run server
uv run pytest                    # Run tests
uv run pytest --cov              # Run tests with coverage

# Testing
uv run pytest -v                 # Verbose output
uv run pytest -k test_user       # Run specific tests
uv run pytest --lf               # Re-run last failed

# Code quality (when set up)
uv run black server.py           # Format code
uv run flake8 server.py          # Lint code
uv run mypy server.py            # Type check

# Git
git status                       # Check status
git add .                        # Stage all changes
git commit -m "message"          # Commit
git push origin <branch>         # Push to remote
```

---

## Additional Resources

### External Documentation

- **MCP Specification:** https://modelcontextprotocol.io/
- **PRAW Documentation:** https://praw.readthedocs.io/
- **Reddit API Rules:** https://www.reddit.com/wiki/api/
- **UV Package Manager:** https://github.com/astral-sh/uv
- **FastMCP Framework:** https://github.com/jlowin/fastmcp

### Internal Documentation

- **User Guide:** README.md
- **Project Status:** UPDATES.md
- **This File:** CLAUDE.md
- **License:** LICENSE (MIT)

### Getting Help

1. **Check existing documentation** (README.md, CLAUDE.md, UPDATES.md)
2. **Search issues** on GitHub (when repo is public)
3. **Review Reddit API docs** for API-specific questions
4. **Review MCP docs** for protocol-specific questions
5. **Create an issue** for bugs or feature requests

---

## Version History

### 0.1.0 (Current)
- Initial implementation
- 7 MCP tools (4 read-only, 3 authenticated)
- AI-driven analytics and recommendations
- Comprehensive documentation
- No tests (technical debt)
- Monolithic architecture (technical debt)

### Planned

#### 0.2.0 (Next)
- Add test suite (90%+ coverage)
- Set up CI/CD pipeline
- Add code quality tools
- Modularize codebase

#### 0.3.0 (Future)
- Implement caching layer
- Add rate limiting
- Convert to async/await
- Enhanced analytics with historical data

---

**Last Updated:** 2025-11-17
**Maintained By:** Arindam Majumder
**For Questions:** See UPDATES.md for contribution guidelines (to be created)
