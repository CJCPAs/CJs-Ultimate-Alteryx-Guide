# The Alteryx Interface

[Home](../../README.md) > [Getting Started](./README.md) > Interface Overview

---

## Overview

When you first open Alteryx Designer, you'll see several key areas. Understanding this interface is crucial for efficient workflow building.

```
┌─────────────────────────────────────────────────────────────────────┐
│  Menu Bar & Toolbar                                                 │
├─────────────────────────────────────────────────────────────────────┤
│  Tool Palette                                                       │
├─────────────────────┬───────────────────────────────────────────────┤
│                     │                                               │
│   Configuration     │                 Canvas                        │
│   Window            │            (Your workspace)                   │
│                     │                                               │
│                     ├───────────────────────────────────────────────┤
│                     │            Results Window                     │
└─────────────────────┴───────────────────────────────────────────────┘
```

This is a typical layout. You can move, resize, or close each window, so yours may look different. To put everything back, use **Options** > **User Settings** > **Restore Defaults**. See [Designer User Interface](https://help.alteryx.com/designer/current/en/get-started/designer-user-interface.html). Release 2026.3 also has an optional "Modern View" preview that looks different.

---

## Main Components

### 1. Tool Palette

The Tool Palette contains all available tools organized by category.

**Categories:**
| Category | Purpose |
|----------|---------|
| **Favorites** | Your most-used tools (customizable) |
| **In/Out** | Read and write data |
| **Preparation** | Clean, filter, transform data |
| **Join** | Combine datasets |
| **Parse** | Extract and manipulate text |
| **Transform** | Reshape data structures |
| **Reporting** | Create reports and charts |
| **Documentation** | Add comments and notes |
| **Spatial** | Geographic analysis |
| **Predictive** | Statistical modeling |
| **Developer** | Custom code (Python, R, etc.) |

**Using the Tool Palette:**
- Click a category tab to see its tools
- Drag tools onto the canvas
- Right-click tools to add to Favorites
- Use the search box to find tools quickly

### 2. Canvas

The canvas is your main workspace where you build workflows.

**Canvas Actions:**
| Action | How To |
|--------|--------|
| Add tool | Drag from palette or right-click > Insert |
| Connect tools | Drag from output anchor to input anchor |
| Move tool | Click and drag |
| Select multiple | Click and drag selection box, or Ctrl+Click |
| Delete | Select and press Delete key |
| Zoom | Ctrl + Mouse wheel, or View menu |
| Pan | Hold Space + drag |

**Canvas Navigation:**
- **Overview Window** (View > Overview): Shows minimap of entire workflow
- **Fit to Window**: Ctrl+0
- **Zoom**: Ctrl + Plus or Ctrl + Minus

### 3. Configuration Window

When you select a tool, the Configuration window shows its settings.

**Key Elements:**
- **Tool name and icon** at the top
- **Configuration options** specific to each tool
- **Annotation** tab for naming the tool and adding notes
- **Help icon** links to documentation

**Tips:**
- Settings apply to the open workflow as you change them, but nothing is saved to disk until you save the workflow
- When nothing is selected, this window shows settings for the whole workflow
- Hover over options for tooltips

### 4. Results Window

After running a workflow, Results shows the data at any selected point.

**Results Features:**
| Feature | Description |
|---------|-------------|
| **Data grid** | View output data rows and columns |
| **Metadata** | See field names, types, and sizes |
| **Messages** | Warnings, errors, and info messages |
| **Profile** | Data profiling statistics (add a Browse tool to see the full profile) |

**Using Results:**
- Click any tool to see its output. Without a Browse tool this is a limited preview (1 MB per tool by default), not all of your data
- Click column headers to sort
- Use the search box to find values
- Right-click columns for options

### 5. Menu Bar

**File Menu:**
- New, Open, Save workflows
- Recent files
- Export options

**Edit Menu:**
- Undo/Redo (Ctrl+Z / Ctrl+Y)
- Cut, Copy, Paste tools
- Find and Replace

**Options Menu:**
- User Settings
- Advanced Options
- Manage Licenses

**View Menu:**
- Show/hide interface elements
- Zoom options
- Window layouts

**Help Menu:**
- Documentation
- Community links
- Sample workflows
- About (shows your version)

### 6. Toolbar

Quick access buttons for common actions:

```
[New] [Open] [Save] [Run] [Schedule] [Undo] [Redo] [Align] [Zoom]
```

**Key Toolbar Buttons:**
| Button | Function | Shortcut |
|--------|----------|----------|
| Run | Execute workflow | Ctrl+R |
| Stop | Cancel running workflow | Ctrl+R (while running) |
| Zoom Fit | Fit workflow to window | Ctrl+0 |

---

## Tool Anchors

Each tool has anchors for connecting to other tools:

```
    Input Anchor(s)      Tool       Output Anchor(s)
         ●───────────[  Tool  ]───────────●
```

**Common Anchor Labels:**
- **L** = Left input (Join); as an output, left records that did not match
- **R** = Right input (Join); as an output, right records that did not match
- **J** = Joined records (Join tool)
- **T** = True output (Filter tool)
- **F** = False output (Filter tool)
- **U** = Unique records (Unique tool)
- **D** = Duplicate records (Unique tool)

---

## Workflow Properties

Click an empty area of the canvas. The Configuration window then shows the workflow's own settings. See [Workflow Configuration](https://help.alteryx.com/designer/current/en/workflows/workflow-configuration.html).

**Meta Info Tab:**
- Workflow name and description
- Author information

**Runtime Tab:**
- Memory limit
- Temporary files location
- AMP Engine on or off
- Disable All Browse Tools
- Enable Performance Profiling

**Events Tab:**
- Run a command before or after the run
- Email notifications

**XML View (advanced):**
- To see the underlying XML, turn on **Display XML in Properties Window** on the **Advanced** tab of User Settings

---

## Interface Customization

### Adjust Panel Sizes
Drag the borders between panels to resize them.

### Show/Hide Panels
- **View** menu > Toggle panels on/off
- Panels: Tool Palette, Overview, Configuration, Results

### Reset the Layout
- **Options** > **User Settings** > **Restore Defaults** returns windows to their default positions

### Dark Mode
Designer has a Dark Mode setting, labeled Beta in the [official documentation](https://help.alteryx.com/current/en/designer/get-started/user-settings/dark-mode.html):
- **Options** > **User Settings** > **Edit User Settings** > **Themes** tab
- It covers only some parts of the interface and not the workflow canvas; you can change canvas colors separately

---

## Essential Keyboard Shortcuts

### General
| Shortcut | Action |
|----------|--------|
| Ctrl+N | New workflow |
| Ctrl+O | Open workflow |
| Ctrl+S | Save workflow |
| Ctrl+R | Run or stop workflow |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| Ctrl+A | Select all tools |
| Delete | Delete selected |

### Canvas Navigation
| Shortcut | Action |
|----------|--------|
| Ctrl+0 | Fit to window |
| Ctrl+Mouse Wheel | Zoom in/out |
| Space+Drag | Pan canvas |

### Tools and Windows
| Shortcut | Action |
|----------|--------|
| F2 | Open the annotation editor for the selected tool |
| Ctrl+Shift+B | Add a Browse tool after the selected tool |
| Ctrl+Alt+C / Ctrl+Alt+R | Show or hide Configuration / Results |

See [Keyboard Shortcuts](../07-Resources/02-Shortcuts.md) or the [official list](https://help.alteryx.com/designer/current/en/get-started/shortcuts-in-alteryx-designer/keyboard-navigation-in-designer.html).

---

## The Workflow Lifecycle

### Building
1. Drag tools to canvas
2. Connect tools with wires
3. Configure each tool's settings

### Running
1. Click Run (or Ctrl+R)
2. Watch progress indicators
3. Check for errors in Results window

### Debugging
1. Click any tool during/after run
2. View its output data
3. Check Messages tab for warnings
4. Use Browse tools to inspect data

### Saving
1. Ctrl+S or File > Save
2. Choose location and filename
3. Workflows save as `.yxmd` files

---

## Best Practices for the Interface

### Organization
- Add Comment tools to explain sections
- Use Tool Containers to group related tools
- Align tools (Ctrl+Shift+Minus for horizontal, Ctrl+Shift+Plus for vertical)
- Use consistent left-to-right flow

### Efficiency
- Learn keyboard shortcuts
- Add frequent tools to Favorites
- Use search in Tool Palette

### Readability
- Rename tools for clarity (select the tool and use the Annotation tab)
- Add annotations to complex configurations
- Keep workflows flowing left-to-right
- Avoid crossing connection lines when possible

---

## Exercise: Explore the Interface

1. Open Alteryx Designer
2. Locate all 5 main interface areas
3. Search for "Formula" in the Tool Palette
4. Drag an Input Data tool to the canvas
5. Try zooming in/out on the canvas
6. Open User Settings (Options > User Settings > Edit User Settings)

---

[← Previous: Installation](02-Installation.md) | [Next: Your First Workflow →](04-First-Workflow.md)
