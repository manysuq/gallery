# Claude-Style Chatbot GUI Design Specification

**Date:** 2026-05-11  
**Project:** Beautiful AI Chatbot Interface with Claude Opus 4.7

## Overview

A production-grade web-based chatbot interface inspired by Claude's design aesthetic, featuring serif typography, smooth animations, and full agent capabilities including web search, file system access, and bash command execution with granular permission controls.

## Core Requirements

### Visual Design
- **Typography:** Serif font (Tiempos Text style) for chat messages, sans-serif for UI elements, monospace for code
- **Animations:** Rich animations including:
  - Message appearance with fade-in and slide-up
  - Character-by-character typing effect for AI responses
  - Smooth hover transitions on interactive elements
  - Animated send button with micro-interactions
  - Typing indicator with bouncing dots
  - Smooth scrolling behavior
- **Layout:** Clean, centered chat interface (max-width ~900px) with header, scrollable messages area, and input section
- **Color Scheme:** Light theme with subtle grays, warm accent colors

### Functional Requirements

#### 1. Chat Interface
- Real-time streaming responses with typing animation
- Message history with user/assistant distinction
- Support for text and image messages
- Code block formatting with syntax highlighting
- Tool use indicators showing what the AI is doing

#### 2. Image Handling
- Drag-and-drop image upload
- Paste from clipboard
- Screenshot capture capability
- Image preview before sending
- Multiple image support
- OCR text extraction from images

#### 3. Web Search (DuckDuckGo)
- Search multiple results simultaneously (3-5 results)
- Parse HTML content from result pages
- Extract and summarize relevant information
- Display search sources in responses

#### 4. File System Access
- Read files from any directory
- List directory contents
- Write/create files
- Navigate file system
- Display file metadata

#### 5. Bash Command Execution
- Execute any bash command through backend
- Permission system with three levels:
  - **Always allow:** User pre-approves specific commands or command types
  - **Ask first:** Dangerous commands require confirmation
  - **Always deny:** Blocked commands
- Command categorization:
  - Safe: ls, pwd, cat, grep, find, echo
  - Write: touch, mkdir, cp, mv, write operations
  - Dangerous: rm, sudo, system modifications
- User can grant blanket permissions for command types
- Real-time command output streaming
- Command history

#### 6. Data Persistence
- Chat history stored in JSON files on disk
- Permission settings in configuration files
- Conversation export/import
- Settings persistence

## Architecture

### Technology Stack
- **Frontend:** Vanilla JavaScript (ES6 modules), HTML5, CSS3
- **Backend:** Node.js with Express.js
- **AI Integration:** Puter.js for Claude Opus 4.7 API access
- **Communication:** REST API + Server-Sent Events (SSE) for streaming

### Project Structure

```
claude-chatbot/
├── public/
│   ├── index.html
│   ├── styles/
│   │   ├── main.css
│   │   ├── chat.css
│   │   ├── animations.css
│   │   └── fonts.css
│   └── js/
│       ├── app.js              # Main application entry
│       ├── chat.js             # Chat UI management
│       ├── api.js              # Backend communication
│       ├── permissions.js      # Permission UI and logic
│       ├── imageHandler.js     # Image upload/paste/screenshot
│       ├── markdown.js         # Markdown and code rendering
│       └── utils.js            # Utility functions
├── server/
│   ├── server.js               # Express server setup
│   ├── routes/
│   │   ├── chat.js             # Chat endpoints
│   │   └── tools.js            # Tool execution endpoints
│   ├── services/
│   │   ├── claude.js           # Claude API integration
│   │   ├── bash.js             # Bash execution with permissions
│   │   ├── search.js           # DuckDuckGo search + HTML parsing
│   │   ├── filesystem.js       # File operations
│   │   └── permissions.js      # Permission management
│   └── storage/
│       ├── conversations/      # Chat history JSON files
│       └── config/             # Settings and permissions
├── package.json
└── README.md
```

### Component Design

#### Frontend Components

**1. Chat Manager (`chat.js`)**
- Manages message rendering
- Handles typing animations (character-by-character)
- Displays tool use indicators
- Auto-scrolls to new messages
- Formats markdown and code blocks

**2. API Client (`api.js`)**
- Communicates with Express backend
- Handles SSE streaming for real-time responses
- Manages conversation state
- Error handling and retries

**3. Permission Manager (`permissions.js`)**
- UI for reviewing command requests
- Permission rule editor
- Command categorization display
- Bulk permission grants (e.g., "allow all read commands")

**4. Image Handler (`imageHandler.js`)**
- Drag-and-drop zone
- Clipboard paste listener
- Screenshot API integration
- Image compression and base64 encoding
- Preview management

#### Backend Services

**1. Claude Service (`claude.js`)**
- Integrates Puter.js for Claude API
- Manages conversation history
- Handles tool use loop
- Streams responses via SSE

**2. Bash Service (`bash.js`)**
- Executes commands via `child_process`
- Checks permissions before execution
- Categorizes commands by risk level
- Streams command output
- Timeout and resource limits

**3. Search Service (`search.js`)**
- Queries DuckDuckGo API
- Fetches and parses HTML from top results
- Extracts main content (removes ads, navigation)
- Returns structured data with summaries

**4. Filesystem Service (`filesystem.js`)**
- Safe file read/write operations
- Directory listing with metadata
- Path validation and sanitization
- Permission checks

**5. Permission Service (`permissions.js`)**
- Loads/saves permission rules from JSON
- Evaluates command against rules
- Supports wildcards and regex patterns
- Permission inheritance (command types)

### Data Flow

#### Message Send Flow
1. User types message and/or attaches images
2. Frontend sends to `/api/chat` with conversation history
3. Backend forwards to Claude via Puter.js with tool definitions
4. Claude responds with text and/or tool use
5. If tool use:
   - Backend checks permissions
   - If allowed: execute and return result
   - If needs approval: send permission request to frontend
   - User approves/denies
   - Continue conversation with tool result
6. Stream final response to frontend via SSE
7. Frontend renders with typing animation
8. Save conversation to JSON file

#### Permission Flow
1. Claude requests bash command execution
2. Backend categorizes command (safe/write/dangerous)
3. Check permission rules:
   - If rule exists: auto-allow or auto-deny
   - If no rule: send permission request to frontend
4. Frontend shows permission dialog with:
   - Command details
   - Risk level
   - Options: Allow once, Always allow, Always allow type, Deny
5. User choice saved to permissions config
6. Command executed or denied
7. Result returned to Claude

### API Endpoints

**POST /api/chat**
- Body: `{ messages: [...], images: [...] }`
- Returns: SSE stream of response chunks

**POST /api/tools/bash**
- Body: `{ command: string }`
- Returns: `{ output: string, exitCode: number }` or permission request

**POST /api/tools/search**
- Body: `{ query: string, numResults: number }`
- Returns: `{ results: [{ title, url, content, summary }] }`

**POST /api/tools/fs/read**
- Body: `{ path: string }`
- Returns: `{ content: string }`

**POST /api/tools/fs/write**
- Body: `{ path: string, content: string }`
- Returns: `{ success: boolean }`

**POST /api/tools/fs/list**
- Body: `{ path: string }`
- Returns: `{ items: [{ name, type, size, modified }] }`

**GET /api/permissions**
- Returns: Current permission rules

**POST /api/permissions**
- Body: `{ rule: { pattern, action, type } }`
- Returns: Updated rules

**GET /api/conversations**
- Returns: List of saved conversations

**GET /api/conversations/:id**
- Returns: Full conversation history

### Security Considerations

1. **Command Execution:**
   - No command executed without permission check
   - Timeout limits (30s default)
   - Resource limits (memory, CPU)
   - No shell injection (use execFile, not exec)
   - Sanitize all inputs

2. **File System:**
   - Path traversal prevention
   - No access to sensitive system files
   - Size limits on reads/writes
   - Validate file types

3. **API Keys:**
   - Puter.js credentials in environment variables
   - Never exposed to frontend
   - Secure storage

4. **Network:**
   - CORS configured for localhost only
   - Rate limiting on endpoints
   - Input validation

### UI/UX Details

#### Typography
- **Chat messages:** Serif font stack: `'Tiempos Text', 'Georgia', 'Times New Roman', serif`
- **UI elements:** Sans-serif: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`
- **Code blocks:** Monospace: `'Fira Code', 'Consolas', 'Monaco', monospace`
- **Font sizes:** 15-16px for body, 13-14px for UI, 13px for code

#### Color Palette
- **Background:** `#FFFFFF` (main), `#F9F9F9` (secondary), `#F3F3F3` (tertiary)
- **Text:** `#1A1A1A` (primary), `#666666` (secondary), `#999999` (tertiary)
- **Borders:** `#E5E5E5`
- **Accent:** `#D97706` (orange/amber for actions)
- **Success:** `#10B981` (green)
- **Warning:** `#F59E0B` (amber)
- **Danger:** `#EF4444` (red)

#### Animations
- **Message appear:** 300ms ease-out, fade + translateY
- **Typing effect:** 20-30ms per character
- **Hover transitions:** 150ms ease
- **Button press:** scale(0.95) with 100ms
- **Typing indicator:** 1.4s infinite wave animation
- **Scroll:** smooth behavior

#### Responsive Behavior
- Max width 900px on desktop
- Full width on mobile with adjusted padding
- Touch-friendly button sizes (min 44px)
- Collapsible sidebar for settings on mobile

### Tool Definitions for Claude

```javascript
const tools = [
  {
    name: "web_search",
    description: "Search the web using DuckDuckGo and retrieve parsed content from multiple results",
    input_schema: {
      type: "object",
      properties: {
        query: { type: "string", description: "Search query" },
        num_results: { type: "number", description: "Number of results to fetch (default 3)", default: 3 }
      },
      required: ["query"]
    }
  },
  {
    name: "read_file",
    description: "Read the contents of a file from the file system",
    input_schema: {
      type: "object",
      properties: {
        path: { type: "string", description: "Absolute or relative file path" }
      },
      required: ["path"]
    }
  },
  {
    name: "write_file",
    description: "Write content to a file, creating it if it doesn't exist",
    input_schema: {
      type: "object",
      properties: {
        path: { type: "string", description: "File path" },
        content: { type: "string", description: "Content to write" }
      },
      required: ["path", "content"]
    }
  },
  {
    name: "list_directory",
    description: "List contents of a directory with metadata",
    input_schema: {
      type: "object",
      properties: {
        path: { type: "string", description: "Directory path" }
      },
      required: ["path"]
    }
  },
  {
    name: "execute_bash",
    description: "Execute a bash command. Requires user permission for dangerous operations.",
    input_schema: {
      type: "object",
      properties: {
        command: { type: "string", description: "Bash command to execute" }
      },
      required: ["command"]
    }
  },
  {
    name: "extract_text_from_image",
    description: "Extract text from an image using OCR",
    input_schema: {
      type: "object",
      properties: {
        image_data: { type: "string", description: "Base64 encoded image" }
      },
      required: ["image_data"]
    }
  }
];
```

### Permission System Design

**Permission Rule Structure:**
```json
{
  "rules": [
    {
      "id": "rule-1",
      "pattern": "ls *",
      "type": "read",
      "action": "allow",
      "created": "2026-05-11T00:00:00Z"
    },
    {
      "id": "rule-2",
      "pattern": "rm *",
      "type": "dangerous",
      "action": "deny",
      "created": "2026-05-11T00:00:00Z"
    }
  ],
  "typePermissions": {
    "read": "allow",
    "write": "ask",
    "dangerous": "ask"
  }
}
```

**Command Categories:**
- **read:** ls, cat, pwd, find, grep, head, tail, less, stat
- **write:** touch, mkdir, cp, mv, echo >, tee
- **dangerous:** rm, sudo, chmod, chown, kill, pkill, dd, mkfs

**Permission Dialog UI:**
```
┌─────────────────────────────────────────┐
│ Command Permission Required             │
├─────────────────────────────────────────┤
│ The AI wants to execute:                │
│                                         │
│ $ rm -rf /tmp/old_files                │
│                                         │
│ Risk Level: ⚠️ DANGEROUS                │
│ Category: File Deletion                 │
│                                         │
│ [Allow Once]  [Always Allow This]      │
│ [Always Allow "dangerous" commands]    │
│ [Deny]                                  │
└─────────────────────────────────────────┘
```

## Implementation Plan

### Phase 1: Backend Foundation
1. Set up Express server with basic routing
2. Implement Claude service with Puter.js integration
3. Create bash execution service with permission checking
4. Implement file system operations
5. Add DuckDuckGo search with HTML parsing

### Phase 2: Frontend Core
1. Create HTML structure with semantic markup
2. Implement CSS with typography and animations
3. Build chat UI with message rendering
4. Add API client with SSE streaming
5. Implement typing animation effect

### Phase 3: Advanced Features
1. Image handling (drag-drop, paste, screenshot)
2. Permission management UI
3. Code syntax highlighting
4. Markdown rendering
5. OCR integration

### Phase 4: Polish & Persistence
1. Conversation storage and loading
2. Settings persistence
3. Error handling and user feedback
4. Performance optimization
5. Testing and bug fixes

## Success Criteria

- ✅ Beautiful, Claude-inspired UI with serif typography
- ✅ Smooth animations including character-by-character typing
- ✅ Full integration with Claude Opus 4.7 via Puter.js
- ✅ Web search with multiple results and content parsing
- ✅ Complete file system access
- ✅ Bash command execution with granular permissions
- ✅ Image support (upload, paste, screenshot, OCR)
- ✅ Persistent chat history and settings in JSON files
- ✅ Responsive, fast, and reliable

## Future Enhancements

- Dark mode toggle
- Multiple conversation threads
- Export conversations as markdown/PDF
- Voice input/output
- Plugin system for custom tools
- Collaborative features (share conversations)
- Mobile app wrapper (Capacitor/Tauri)
