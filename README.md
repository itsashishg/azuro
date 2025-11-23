# Azuro - Features & Documentation

## 📋 Overview

**Azuro** is a powerful VS Code extension that brings Azure DevOps task management directly into your editor. Manage work items, track time, create branches, and stay in your development flow without switching contexts.

---

## ✨ Key Features

### 🎯 Task Management
- **View All Work Items**: Browse all work items from your Azure DevOps project in a clean, organized list
- **Advanced Filtering**: Filter tasks by type, state, or search by title/ID
- **Sticky Filters**: Filters remain visible while scrolling through your task list
- **Sort Options**: Sort by recently updated or priority
- **Quick Actions**: Open tasks in browser with one click

### 📝 Detailed Work Item View
- **Inline Editing**: Edit work item details directly in VS Code
- **Rich Information Display**: View title, description, state, priority, assignee, area path, iteration, and tags
- **Comments Section**: Read and add comments without leaving your editor
- **Real-time Updates**: Changes sync immediately with Azure DevOps

### ⏱️ Time Tracking & Workflow
- **Built-in Timer**: Start, pause, resume, and stop timers for work items
- **Automatic State Management**: Work items automatically transition states when you start/stop/complete
- **Git Integration**: Automatically create branches when starting work on a task
- **PR Creation**: Quick PR creation when completing tasks

### ⚙️ Settings & Configuration
- **Easy Setup**: In-app setup wizard to get started quickly
- **Settings Page**: Dedicated settings view to manage all configurations
- **Multiple Auth Methods**: Support for both OAuth (Microsoft Entra ID) and Personal Access Tokens
- **Workflow Customization**: Configure custom states for start, stop, and complete actions

---

## 🚀 Installation

### From VSIX File

1. Download the latest `azuro-x.x.x.vsix` file
2. Open VS Code
3. Go to Extensions view (`Cmd+Shift+X` or `Ctrl+Shift+X`)
4. Click the `...` menu at the top of the Extensions view
5. Select **Install from VSIX...**
6. Choose the downloaded `.vsix` file
7. Reload VS Code when prompted

### From VS Code Marketplace (Coming Soon)

Search for "Azuro" in the Extensions view and click Install.

---

## 🔧 Getting Started

### Initial Setup

1. **Open Azuro View**: Click the Azuro icon in the Activity Bar (left sidebar)

2. **Configure Connection**: On first launch, you'll see a setup wizard
   - Paste any Azure DevOps URL (work item or project URL)
   - Choose authentication method:
     - **OAuth**: Use your Microsoft account (recommended)
     - **PAT**: Use a Personal Access Token

3. **Start Managing Tasks**: Once configured, your work items will load automatically

### Quick Setup via Settings

Alternatively, open the settings page:
- Click the **settings gear icon** in the Azuro view title bar
- Or run **"Azuro: Open Settings"** from Command Palette (`Cmd+Shift+P`)

---

## 📖 How to Use

### Viewing Tasks

- **Browse**: Scroll through your work items in the main list
- **Filter**: Use the search box to filter by title or ID
- **Filter by Type**: Select specific work item types (Task, Bug, User Story, etc.)
- **Filter by State**: Filter by work item state (To Do, In Progress, Done, etc.)
- **Sort**: Choose between "Recently Updated" or "Priority" sorting

### Working with Tasks

1. **View Details**: Click any task card to see full details
2. **Edit Information**: Click on any field to edit (title, state, priority, assignee, etc.)
3. **Start Work**: Click "Start" to begin working on a task
   - Timer starts automatically
   - You'll be prompted to create a Git branch
   - Task state changes to your configured "start" state
4. **Complete Task**: Click "Complete" when done
   - Timer stops
   - Task moves to "Done" state
   - Option to create a Pull Request

### Managing Settings

Access settings via the gear icon or Command Palette:

**Available Settings:**
- **Organization URL**: Your Azure DevOps organization URL
- **Project Name**: Your project name
- **Authentication Method**: OAuth or PAT
- **Personal Access Token**: Required if using PAT auth
- **Stop State**: State to transition to when stopping timer (default: "To Do")
- **Complete State**: State to transition to when completing (default: "Done")

---

## ⚙️ Configuration Reference

### Extension Settings

Configure these in VS Code Settings (`Cmd+,`) or via the Azuro Settings page:

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `azuro.orgUrl` | string | - | Azure DevOps Organization URL |
| `azuro.project` | string | - | Azure DevOps Project Name |
| `azuro.authMethod` | enum | `oauth` | Authentication method: `oauth` or `pat` |
| `azuro.pat` | string | - | Personal Access Token (required for PAT auth) |
| `azuro.workflow.stopState` | string | `To Do` | Target state when stopping timer |
| `azuro.workflow.completeState` | string | `Done` | Target state when completing task |
| `azuro.user.identity` | string | - | User identity for task assignment |

### Authentication Methods

#### OAuth (Recommended)
- Uses Microsoft Entra ID (Azure AD)
- No token management required
- Automatically refreshes credentials
- More secure

#### Personal Access Token (PAT)
- Requires manual token creation in Azure DevOps
- Token needs **Work Items (Read & Write)** permissions
- Must be refreshed manually when expired

**Creating a PAT:**
1. Go to Azure DevOps → User Settings → Personal Access Tokens
2. Click "New Token"
3. Set name and expiration
4. Select scopes: **Work Items (Read & Write)**
5. Copy the generated token
6. Paste into Azuro settings

---

## 🐛 Debugging & Troubleshooting

### Common Issues

#### Tasks Not Loading
1. **Check Configuration**: Verify org URL and project name are correct
2. **Check Authentication**: Ensure PAT is valid or OAuth is authorized
3. **Check Permissions**: Verify you have access to the project
4. **View Console**: Open Developer Tools (`Help → Toggle Developer Tools`) and check for errors

#### Timer Not Starting
- Ensure you have write permissions on the work item
- Check that the target state exists in your project
- Verify Git repository is initialized if branch creation fails

#### Settings Not Saving
- Check VS Code has permission to write to settings
- Try saving in User settings vs Workspace settings
- Check for conflicting settings in `.vscode/settings.json`

### Debug Mode

Enable VS Code's debug mode to see detailed logs:
1. Open Command Palette (`Cmd+Shift+P`)
2. Run **"Developer: Set Log Level..."**
3. Select **"Debug"**
4. Check Output panel → "Azuro" channel

### Reset Configuration

If you need to start fresh:
1. Open Azuro Settings page
2. Click **"Reset Configuration"**
3. Confirm the action
4. Reconfigure your connection

---

## 🔒 Security & Privacy

- **Credentials**: PATs are stored securely in VS Code's secret storage
- **OAuth Tokens**: Managed by VS Code's authentication provider
- **Data**: No data is sent to third parties; all communication is directly with Azure DevOps
- **Local Storage**: Timer state and preferences stored locally

---

## 🎨 UI Features

### Sticky Filters
Filters remain visible at the top while you scroll through tasks, making it easy to adjust filters without losing your place.

### Responsive Design
Clean, modern interface that adapts to VS Code themes (light/dark mode).

### Keyboard Shortcuts
- `Cmd+Shift+P` → "Azuro: Open Settings" to access settings
- Click task cards to view details
- Use native VS Code navigation

---

## 📝 Workflow Integration

### Git Branch Creation
When starting a task, Azuro can automatically create a Git branch:
- Branch name format: `feature/{task-id}-{task-title-slug}`
- Prompts before creating
- Switches to new branch automatically

### Pull Request Creation
When completing a task, if you're on a related branch:
- Prompts to create a PR
- Opens Azure DevOps PR creation page
- Pre-fills source branch

---

## 🔄 State Management

Azuro automatically manages work item states based on your workflow:

| Action | Default State Transition |
|--------|-------------------------|
| Start Work | → "In Progress" (or configured start state) |
| Stop Timer | → "To Do" (configurable) |
| Complete Task | → "Done" (configurable) |

Customize these transitions in Settings to match your team's workflow.

---

## 📊 Supported Work Item Types

Azuro supports all Azure DevOps work item types:
- Task
- Bug
- User Story
- Feature
- Epic
- Issue
- Test Case
- And custom work item types

---

## 🆘 Support & Feedback

- **Issues**: Report bugs or request features via GitHub Issues
- **Documentation**: Check README.md for additional information
- **Updates**: Extension updates automatically via VS Code

---

## 📜 Version History

### 1.0.0 (Current)
- ✅ Complete task management interface
- ✅ Inline editing capabilities
- ✅ Time tracking with timer
- ✅ Git integration
- ✅ Settings page
- ✅ Sticky filters
- ✅ OAuth & PAT authentication
- ✅ Comments support
- ✅ Advanced filtering and sorting

---

## 🙏 Credits

Built with ❤️ for developers who want to stay in their flow by *.

**Technologies:**
- VS Code Extension API
- Azure DevOps Node API
- TypeScript
- HTML/CSS/JavaScript

---

## 📄 License

See LICENSE file for details.
