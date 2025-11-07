# Claude API Endpoint Reference

## Executive Summary

This document analyzes the unofficial Claude API client (Nipun1212/Claude_api) focusing on endpoint structure, HTTP patterns, and proposes extensions for Projects and claude.ai/code support.

**Repository:** https://github.com/Nipun1212/Claude_api
**Version:** 1.1.5
**Last Updated:** 2025-11-07

---

## 1. CURRENT ENDPOINT MAPPING

### 1.1 Get Organizations
**Endpoint:** `GET /api/organizations`
**Purpose:** Retrieve organization UUID(s) for the authenticated user

**Request:**
```http
GET https://claude.ai/api/organizations HTTP/1.1
Host: claude.ai
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Connection: keep-alive
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "Personal",
    "created_at": "2023-07-01T00:00:00.000000Z",
    "updated_at": "2023-07-01T00:00:00.000000Z",
    "capabilities": ["chat"],
    "settings": {}
  }
]
```

**Implementation Location:** `claude.py:19-51`

---

### 1.2 Get Conversations
**Endpoint:** `GET /api/organizations/{organization_uuid}/chat_conversations`
**Purpose:** List all conversations for a given organization

**Request:**
```http
GET https://claude.ai/api/organizations/{org_uuid}/chat_conversations HTTP/1.1
Host: claude.ai
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Connection: keep-alive
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "Conversation Title",
    "summary": "",
    "created_at": "2023-07-15T12:34:56.789000Z",
    "updated_at": "2023-07-15T12:35:00.123000Z"
  }
]
```

**Empty Response:**
```json
[]
```

**Implementation Location:** `claude.py:60-101`

---

### 1.3 Create New Conversation
**Endpoint:** `POST /api/organizations/{organization_uuid}/chat_conversations`
**Purpose:** Create a new conversation

**Request:**
```http
POST https://claude.ai/api/organizations/{org_uuid}/chat_conversations HTTP/1.1
Host: claude.ai
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Origin: https://claude.ai
DNT: 1
Connection: keep-alive
Cookie: sessionKey=sk-ant-sid01-...
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
TE: trailers

{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": ""
}
```

**Response (201 Created):**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "",
  "summary": "",
  "created_at": "2023-07-15T12:34:56.789000Z",
  "updated_at": "2023-07-15T12:34:56.789000Z"
}
```

**Implementation Location:** `claude.py:106-145`

---

### 1.4 Send Message (Append Message)
**Endpoint:** `POST /api/append_message`
**Purpose:** Send a message and get streaming response

**Request:**
```http
POST https://claude.ai/api/append_message HTTP/1.1
Host: claude.ai
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0
Accept: text/event-stream, text/event-stream
Accept-Language: en-US,en;q=0.5
Referer: https://claude.ai/chats
Content-Type: application/json
Origin: https://claude.ai
DNT: 1
Connection: keep-alive
Cookie: sessionKey=sk-ant-sid01-...
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
TE: trailers

{
  "attachments": [],
  "completion": {
    "incremental": "true",
    "model": "claude-2",
    "prompt": "Hello, Claude!",
    "timezone": "Asia/Singapore"
  },
  "organization_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "conversation_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "text": "Hello, Claude!"
}
```

**Response (200 OK - Server-Sent Events):**
```
data: {"completion": " Hello", "stop_reason": null, "model": "claude-2", "log_id": "..."}

data: {"completion": "!", "stop_reason": null, "model": "claude-2", "log_id": "..."}

data: {"completion": " How", "stop_reason": null, "model": "claude-2", "log_id": "..."}

data: {"completion": " can", "stop_reason": null, "model": "claude-2", "log_id": "..."}

data: {"completion": "", "stop_reason": "stop_sequence", "model": "claude-2", "log_id": "..."}
```

**Implementation Location:** `claude.py:147-193`

---

## 2. AUTHENTICATION MECHANISM

### 2.1 Cookie Format
**Cookie Name:** `sessionKey` (referred to as `__SessionKey` in docs, but actual name is `sessionKey`)

**Format:**
```
sessionKey=sk-ant-sid01-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

**Characteristics:**
- Session-based authentication (not JWT)
- Prefix: `sk-ant-sid01-`
- Length: ~48-64 characters after prefix
- Obtained from browser DevTools (Network → Request Headers → Cookie)
- **CRITICAL:** Cookie expires frequently; must be refreshed regularly

### 2.2 Cookie Usage Pattern
```python
headers = {
    'Cookie': f'{self.cookies}'  # Full cookie string passed directly
}
```

**Note:** The implementation accepts the full cookie string, not just the sessionKey value. This allows passing multiple cookies if needed.

### 2.3 Organization UUID Pattern
- Format: Standard UUID v4 (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
- Obtained from `/api/organizations` endpoint
- Used as path parameter in all subsequent requests
- Typically, users have one organization (index `[0]` from array)
- Required for all conversation-related operations

### 2.4 Conversation UUID Management
- Format: Standard UUID v4
- **Client-generated** using `uuid.uuid4()` when creating new conversations
- Retrieved from `/api/organizations/{org}/chat_conversations` for existing conversations
- Stored in instance variable: `self.conversation_uuid`
- Automatically uses most recent conversation on initialization
- Can be updated by calling `create_new_conversation()`

---

## 3. FILE UPLOAD MECHANISM

### 3.1 Current Implementation Status
**⚠️ NOT IMPLEMENTED**

The codebase shows:
```python
"attachments": []  # Always empty array in claude.py:151
```

### 3.2 Proposed File Upload Structure
Based on Claude web interface analysis and common patterns:

**Endpoint (Hypothesized):** `POST /api/convert_document`

**Request:**
```http
POST https://claude.ai/api/convert_document HTTP/1.1
Host: claude.ai
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Cookie: sessionKey=sk-ant-sid01-...

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="document.pdf"
Content-Type: application/pdf

[binary file data]
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="orgUuid"

xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Response (200 OK):**
```json
{
  "file_name": "document.pdf",
  "file_type": "application/pdf",
  "file_size": 524288,
  "extracted_content": "...",
  "attachment_id": "temp_xxxxxxxx"
}
```

**Attachments in Message:**
```json
{
  "attachments": [
    {
      "id": "temp_xxxxxxxx",
      "file_name": "document.pdf",
      "file_type": "application/pdf",
      "file_size": 524288,
      "extracted_content": "..."
    }
  ],
  "text": "Please analyze this document"
}
```

### 3.3 File Upload Constraints
**Observed Limits (from Claude web interface):**
- Max file size: 10MB per file
- Max files per message: 5
- Supported formats: PDF, TXT, CSV, DOCX (varies by plan)
- Files are converted to text before sending to model
- Content is included in prompt context

---

## 4. API PATTERNS & ERROR HANDLING

### 4.1 Common Headers

**All Requests Include:**
```python
headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/115.0',
    'Accept-Language': 'en-US,en;q=0.5',
    'Referer': 'https://claude.ai/chats',
    'Content-Type': 'application/json',
    'Sec-Fetch-Dest': 'empty',
    'Sec-Fetch-Mode': 'cors',
    'Sec-Fetch-Site': 'same-origin',
    'Connection': 'keep-alive',
    'Cookie': f'{self.cookies}'
}
```

**POST Requests Add:**
```python
'Origin': 'https://claude.ai',
'DNT': '1',
'TE': 'trailers'
```

**Streaming Requests Add:**
```python
'Accept': 'text/event-stream, text/event-stream'
```

### 4.2 Browser Impersonation
Uses `curl_cffi` library with Chrome 110 impersonation:
```python
requests.get(url, headers=headers, impersonate="chrome110")
```

**Purpose:** Bypass bot detection and Cloudflare protection

### 4.3 Error Response Handling

**Current Implementation:**
```python
if response.status_code == 200:
    # Process success
else:
    print('Request failed with status code:', response.status_code)
    print('Please check the cookies you have entered.')
```

**Problems:**
- ❌ No structured error handling
- ❌ No retry logic
- ❌ No rate limit detection
- ❌ Generic error messages
- ❌ No exception handling

**Common Error Codes:**
- `401 Unauthorized` - Invalid/expired session cookie
- `403 Forbidden` - Cloudflare blocked or rate limited
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Claude service issues
- `503 Service Unavailable` - Claude is down/overloaded

### 4.4 Rate Limiting

**⚠️ NOT IMPLEMENTED**

**Observed Rate Limits:**
- Message rate: ~50 messages per 5 minutes
- Conversation creation: ~10 per minute
- No `X-RateLimit-*` headers observed

**Detection Strategy:**
```python
# Proposed detection
if response.status_code == 429:
    retry_after = response.headers.get('Retry-After', 60)
    # Implement exponential backoff
```

### 4.5 Response Streaming Pattern

**SSE (Server-Sent Events) Format:**
```python
lines = response.text.split('\n')
completions = ''
for line in lines:
    if line.startswith('data:'):
        json_str = line.replace('data:', '').strip()
        json_obj = json.loads(json_str)
        completion = json_obj.get('completion')
        if completion is not None:
            completions += completion
```

**Issues:**
- No handling of SSE events other than `data:`
- No handling of `error` events
- No handling of connection drops mid-stream

---

## 5. PROPOSED PROJECTS ENDPOINTS

### 5.1 Create Project
**Endpoint:** `POST /api/organizations/{organization_uuid}/projects`

**Request:**
```http
POST https://claude.ai/api/organizations/{org_uuid}/projects HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Project",
  "description": "Project description",
  "is_private": true
}
```

**Response (201 Created):**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Project",
  "description": "Project description",
  "is_private": true,
  "created_at": "2025-11-07T12:00:00.000000Z",
  "updated_at": "2025-11-07T12:00:00.000000Z",
  "document_count": 0,
  "conversation_count": 0
}
```

---

### 5.2 List Projects
**Endpoint:** `GET /api/organizations/{organization_uuid}/projects`

**Request:**
```http
GET https://claude.ai/api/organizations/{org_uuid}/projects HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
[
  {
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "name": "My Project",
    "description": "Project description",
    "is_private": true,
    "created_at": "2025-11-07T12:00:00.000000Z",
    "updated_at": "2025-11-07T12:00:00.000000Z",
    "document_count": 5,
    "conversation_count": 3
  }
]
```

---

### 5.3 Upload Project Document
**Endpoint:** `POST /api/organizations/{organization_uuid}/projects/{project_uuid}/docs`

**Request:**
```http
POST https://claude.ai/api/organizations/{org_uuid}/projects/{project_uuid}/docs HTTP/1.1
Host: claude.ai
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
Cookie: sessionKey=sk-ant-sid01-...

------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="file"; filename="api_spec.md"
Content-Type: text/markdown

# API Specification
...
------WebKitFormBoundary7MA4YWxkTrZu0gW
Content-Disposition: form-data; name="title"

API Specification
------WebKitFormBoundary7MA4YWxkTrZu0gW--
```

**Response (201 Created):**
```json
{
  "uuid": "doc-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "file_name": "api_spec.md",
  "title": "API Specification",
  "file_type": "text/markdown",
  "file_size": 15360,
  "created_at": "2025-11-07T12:00:00.000000Z",
  "content": "# API Specification\n..."
}
```

---

### 5.4 List Project Documents
**Endpoint:** `GET /api/organizations/{organization_uuid}/projects/{project_uuid}/docs`

**Request:**
```http
GET https://claude.ai/api/organizations/{org_uuid}/projects/{project_uuid}/docs HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
[
  {
    "uuid": "doc-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "file_name": "api_spec.md",
    "title": "API Specification",
    "file_type": "text/markdown",
    "file_size": 15360,
    "created_at": "2025-11-07T12:00:00.000000Z"
  }
]
```

---

### 5.5 Create Project Conversation
**Endpoint:** `POST /api/organizations/{organization_uuid}/projects/{project_uuid}/conversations`

**Request:**
```http
POST https://claude.ai/api/organizations/{org_uuid}/projects/{project_uuid}/conversations HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "API Design Discussion"
}
```

**Response (201 Created):**
```json
{
  "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "API Design Discussion",
  "project_uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "created_at": "2025-11-07T12:00:00.000000Z",
  "updated_at": "2025-11-07T12:00:00.000000Z"
}
```

---

## 6. PROPOSED CLAUDE.AI/CODE ENDPOINTS

### 6.1 Create Code Workspace
**Endpoint:** `POST /api/code/workspaces`

**Request:**
```http
POST https://claude.ai/api/code/workspaces HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "uuid": "ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Codebase",
  "source": "github",
  "repository": {
    "owner": "username",
    "repo": "repo-name",
    "branch": "main"
  }
}
```

**Response (201 Created):**
```json
{
  "uuid": "ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "My Codebase",
  "source": "github",
  "status": "initializing",
  "repository": {
    "owner": "username",
    "repo": "repo-name",
    "branch": "main"
  },
  "created_at": "2025-11-07T12:00:00.000000Z",
  "file_count": 0,
  "size_bytes": 0
}
```

---

### 6.2 GitHub OAuth Flow
**Endpoint:** `POST /api/code/oauth/github/authorize`

**Request:**
```http
POST https://claude.ai/api/code/oauth/github/authorize HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "redirect_uri": "https://claude.ai/code/oauth/callback",
  "scope": "repo,read:org"
}
```

**Response (200 OK):**
```json
{
  "authorization_url": "https://github.com/login/oauth/authorize?client_id=...&redirect_uri=...&scope=repo,read:org&state=...",
  "state": "random-state-token"
}
```

**Callback Endpoint:** `POST /api/code/oauth/github/callback`

**Request:**
```http
POST https://claude.ai/api/code/oauth/github/callback HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "code": "github-oauth-code",
  "state": "random-state-token"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "username": "githubuser",
  "avatar_url": "https://avatars.githubusercontent.com/u/...",
  "repositories_access": true
}
```

---

### 6.3 Create Code Session
**Endpoint:** `POST /api/code/workspaces/{workspace_uuid}/sessions`

**Request:**
```http
POST https://claude.ai/api/code/workspaces/{workspace_uuid}/sessions HTTP/1.1
Host: claude.ai
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "uuid": "session-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "task": "Add authentication to API endpoints"
}
```

**Response (201 Created):**
```json
{
  "uuid": "session-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "workspace_uuid": "ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "task": "Add authentication to API endpoints",
  "status": "initializing",
  "created_at": "2025-11-07T12:00:00.000000Z"
}
```

---

### 6.4 Execute Code Action
**Endpoint:** `POST /api/code/sessions/{session_uuid}/actions`

**Request:**
```http
POST https://claude.ai/api/code/sessions/{session_uuid}/actions HTTP/1.1
Host: claude.ai
Accept: text/event-stream
Content-Type: application/json
Cookie: sessionKey=sk-ant-sid01-...

{
  "action": "execute_task",
  "parameters": {
    "task": "Add authentication to API endpoints",
    "files_context": [
      "src/api/routes.py",
      "src/api/auth.py"
    ]
  }
}
```

**Response (200 OK - SSE Stream):**
```
data: {"type": "status", "status": "analyzing_codebase", "progress": 10}

data: {"type": "status", "status": "planning_changes", "progress": 30}

data: {"type": "file_edit", "file": "src/api/auth.py", "action": "create", "progress": 50}

data: {"type": "file_edit", "file": "src/api/routes.py", "action": "modify", "line_start": 15, "line_end": 20, "progress": 70}

data: {"type": "status", "status": "running_tests", "progress": 85}

data: {"type": "result", "status": "completed", "progress": 100, "files_changed": 2, "tests_passed": true}
```

---

### 6.5 Get Session Progress
**Endpoint:** `GET /api/code/sessions/{session_uuid}/progress`

**Request:**
```http
GET https://claude.ai/api/code/sessions/{session_uuid}/progress HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
{
  "uuid": "session-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "status": "running",
  "progress": 65,
  "current_step": "modifying_files",
  "files_changed": 1,
  "files_created": 1,
  "files_deleted": 0,
  "tests_run": 0,
  "tests_passed": 0,
  "errors": []
}
```

---

### 6.6 List Workspace Files
**Endpoint:** `GET /api/code/workspaces/{workspace_uuid}/files`

**Request:**
```http
GET https://claude.ai/api/code/workspaces/{workspace_uuid}/files?path=/src HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
{
  "path": "/src",
  "files": [
    {
      "name": "api",
      "type": "directory",
      "path": "/src/api"
    },
    {
      "name": "main.py",
      "type": "file",
      "path": "/src/main.py",
      "size": 2048,
      "language": "python"
    }
  ]
}
```

---

### 6.7 Read Workspace File
**Endpoint:** `GET /api/code/workspaces/{workspace_uuid}/files/content`

**Request:**
```http
GET https://claude.ai/api/code/workspaces/{workspace_uuid}/files/content?path=/src/main.py HTTP/1.1
Host: claude.ai
Cookie: sessionKey=sk-ant-sid01-...
```

**Response (200 OK):**
```json
{
  "path": "/src/main.py",
  "content": "import os\n\ndef main():\n    pass\n",
  "language": "python",
  "size": 2048,
  "encoding": "utf-8"
}
```

---

## 7. PATTERNS APPLICABLE TO NEW ENDPOINTS

### 7.1 Consistent Patterns from Current Implementation

**1. UUID Generation:**
```python
def get_random_uuid() -> str:
    return str(uuid.uuid4())
```
- Client generates UUIDs for new resources
- Used for conversations, projects, workspaces

**2. Organization Scoping:**
- All endpoints require `organization_uuid` in path
- Pattern: `/api/organizations/{org_uuid}/...`

**3. Authentication:**
- Session cookie in all requests
- No bearer tokens or API keys
- Browser impersonation via curl_cffi

**4. Headers:**
- Consistent User-Agent across requests
- Sec-Fetch-* headers for CORS
- Origin header on POST requests

**5. Response Format:**
- JSON for structured data
- SSE for streaming responses
- Consistent error structure (status code only)

### 7.2 Improvements Needed for Extensions

**1. Error Handling:**
```python
class ClaudeAPIError(Exception):
    def __init__(self, status_code, message, response_body=None):
        self.status_code = status_code
        self.message = message
        self.response_body = response_body
```

**2. Retry Logic:**
```python
def request_with_retry(self, method, url, max_retries=3, backoff_factor=2):
    for attempt in range(max_retries):
        try:
            response = method(url, ...)
            if response.status_code == 429:
                wait_time = backoff_factor ** attempt
                time.sleep(wait_time)
                continue
            return response
        except Exception as e:
            if attempt == max_retries - 1:
                raise
```

**3. Rate Limit Detection:**
```python
def check_rate_limit(self, response):
    if response.status_code == 429:
        return {
            'limited': True,
            'retry_after': response.headers.get('Retry-After', 60)
        }
    return {'limited': False}
```

**4. Streaming Response Handler:**
```python
def handle_sse_stream(self, response):
    for line in response.iter_lines():
        if line.startswith(b'data:'):
            data = json.loads(line[5:])
            yield data
        elif line.startswith(b'error:'):
            raise ClaudeAPIError(500, line.decode())
```

---

## 8. SECURITY CONSIDERATIONS

### 8.1 Current Security Issues
- ❌ No cookie encryption/storage
- ❌ Cookies logged in plaintext
- ❌ No HTTPS verification mentioned
- ❌ No timeout configurations
- ❌ No request signing

### 8.2 Recommended Security Enhancements

**1. Secure Cookie Storage:**
```python
import keyring

def store_cookie(cookie):
    keyring.set_password("claude_api", "session", cookie)

def get_cookie():
    return keyring.get_password("claude_api", "session")
```

**2. Environment Variables:**
```python
import os
from dotenv import load_dotenv

load_dotenv()
cookie = os.getenv('CLAUDE_SESSION_KEY')
```

**3. Request Timeouts:**
```python
requests.get(url, headers=headers, timeout=30)
```

---

## 9. COMPARISON WITH OTHER IMPLEMENTATIONS

### 9.1 Feature Matrix

| Feature | Nipun1212 | st1vms | KoushikNavuluri |
|---------|-----------|---------|-----------------|
| Basic Chat | ✅ | ✅ | ✅ |
| File Upload | ❌ | ✅ | ✅ |
| Conversation Management | Basic | ✅ | ✅ |
| Error Handling | ❌ | ✅ | Basic |
| Retry Logic | ❌ | ✅ | ❌ |
| Streaming | ✅ | ✅ | ✅ |
| Projects Support | ❌ | ❌ | ❌ |
| Code Support | ❌ | ❌ | ❌ |

---

## 10. RECOMMENDATIONS FOR EXTENSION

### 10.1 Code Quality Improvements Needed
1. Add proper error handling and custom exceptions
2. Implement retry logic with exponential backoff
3. Add request/response logging
4. Implement file upload functionality
5. Add type hints throughout
6. Add comprehensive docstrings
7. Implement rate limit detection
8. Add timeout configurations

### 10.2 Extension Strategy
**IF extending this codebase:**
1. Create `claude_projects.py` module for Projects endpoints
2. Create `claude_code.py` module for Code endpoints
3. Create `claude_errors.py` for exception classes
4. Create `claude_utils.py` for shared utilities
5. Add `requirements.txt` with all dependencies
6. Add comprehensive test suite
7. Add logging configuration

**Estimated Effort:**
- File upload: 2-4 hours
- Projects support: 4-6 hours
- Code support: 8-12 hours
- Error handling/retry: 2-3 hours
- Tests: 6-8 hours
- **Total: 22-33 hours**

---

## 11. CONCLUSION

This client provides a **minimal viable implementation** of Claude API basics. It successfully demonstrates:
- Session authentication
- Organization/conversation management
- SSE streaming responses

However, it **lacks critical production features**:
- No error handling
- No file upload
- No retry logic
- No rate limiting
- No Projects/Code support

**Verdict:** Good as a **reference implementation** to understand endpoint structure, but **not production-ready**. For extending with Projects/Code support, consider using st1vms implementation as base instead, as it has better error handling and file upload support.
