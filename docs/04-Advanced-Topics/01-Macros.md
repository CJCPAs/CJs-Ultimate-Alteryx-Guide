# Building Macros

[Home](../../README.md) > [Advanced Topics](./README.md) > Macros

---

## What is a Macro?

A macro is a workflow packaged as a reusable tool. Build it once, use it anywhere - like creating your own custom Alteryx tool.

---

## Types of Macros

### Standard Macro
Runs once, like a regular workflow.
- Encapsulates common operations
- Accepts input, produces output
- Most common type

### Batch Macro
Runs multiple times with different parameters.
- Processes groups of data
- Iterates through control values
- Good for repeating operations

### Iterative Macro
Runs repeatedly until a condition is met.
- Loops until criteria satisfied
- Used for convergence problems
- Recursive-like operations

### Location Optimizer Macro
Specialized for spatial analysis.
- Finds optimal locations
- Used with Trade Area tools

---

## Creating a Standard Macro

### Step 1: Build the Workflow
Create the logic you want to reuse:
```
[Input]──[Select]──[Filter]──[Formula]──[Output]
```

### Step 2: Add Macro Input/Output
Replace Input Data with **Macro Input** tool:
1. Delete Input Data
2. Add Macro Input from Interface category
3. Connect to your workflow

Replace output with **Macro Output** tool:
1. Delete Output Data
2. Add Macro Output
3. Connect from your workflow

### Step 3: Save as Macro
1. **File** > **Save As**
2. Change file type to **Macro (.yxmc)**
3. Save to accessible location

**Shortcut:** Select tools on the canvas, right-click, and choose **Convert to Macro**. Save and run the workflow first. Some tools (such as Python and In-DB) and data types cannot be converted this way. See [Macros](https://help.alteryx.com/designer/current/en/apps-and-macros/macros.html).

### Step 4: Use the Macro
1. Right-click canvas > **Insert** > **Macro**
2. Browse to your .yxmc file
3. Use like any other tool

---

## Macro Interface Tools

### Macro Input
Brings data into the macro:
```
Configuration:
- Input Name: Data
- Anchor Abbreviation: I
```

### Macro Output
Sends data out of the macro:
```
Configuration:
- Output Name: Results
- Anchor Abbreviation: O
```

### Interface Tools
Add user-configurable options:

| Tool | Purpose |
|------|---------|
| **Text Box** | User text input |
| **Drop Down** | Selection from list |
| **Check Box** | True/False option |
| **File Browse** | File selection |
| **Numeric Up Down** | Number input |
| **List Box** | Multiple selection |

---

## Adding User Configuration

### Example: Configurable Filter Macro

```
1. Macro Input → brings in data
2. Filter tool → filter condition
3. Interface: Drop Down → user selects column
4. Interface: Text Box → user enters value
5. Action tool → connects interface to Filter
6. Macro Output → sends filtered data
```

### Action Tool
Connects interface inputs to tool configurations:
```
Interface Tool → Action → Target Tool
(User input)     (Maps)   (Updates config)
```

Action Types:
- Update Value (replace a setting with what the user entered)
- Update Value with Formula
- Update Select tool (with a multi-select List Box)
- Update Raw XML with Formula (advanced; needs care with XML)

The choices depend on the tool you connect to. See [Action Tool](https://help.alteryx.com/20231/en/designer/tools/interface-tools/action-tool.html).

---

## Batch Macros

### Purpose
Run the same process for different groups or parameters.

### Structure
```
[Control Parameter]──┐
                     ├──[Your Logic]──[Macro Output]
[Macro Input]────────┘
```

Group By settings on the macro let each control value receive only its own rows. **Without a Group By, every iteration processes all of the data**, which multiplies the output.

### Control Parameter
Defines what changes each iteration:
```
Example: Run report for each region
Control Parameter: Region
Values: North, South, East, West
```

### Creating Batch Macro
1. Add Control Parameter tool
2. Add Macro Input for data
3. Build processing logic
4. Add Macro Output
5. Save as .yxmc

### Using Batch Macro
The batch macro appears with two inputs:
- Control input (parameters)
- Data input

---

## Iterative Macros

### Purpose
Repeat until a condition is met.

### Structure
```
[Macro Input]──[Process]──[Check Condition]──[Macro Output]
                    ↑              │
                    └──────────────┘ (loop back if not done)
```

### Key Components
1. **Macro Input**: Starting data
2. **Iteration Output**: Data to pass to next iteration
3. **Condition**: When to stop
4. **Macro Output**: Final results
5. **Maximum iterations**: A safety limit set in the Interface Designer. If the macro stops because it hit the limit, records may be unfinished, so check for that

### Example: Newton-Raphson
Find the square root of 20. Each step averages the estimate with 20 ÷ estimate, and stops when the change is less than 0.001:
```
Start:       Estimate = 5
Iteration 1: Estimate = 4.5       (change 0.5)
Iteration 2: Estimate = 4.47222   (change 0.0278)
Iteration 3: Estimate = 4.47214   (change 0.00009, so stop)
```

---

## Macro Best Practices

### 1. Document Your Macro
Add comments and help text:
- What does it do?
- What inputs are expected?
- What outputs are produced?

### 2. Handle Edge Cases
- Empty inputs
- Null values
- Unexpected data types

### 3. Use Meaningful Names
For inputs, outputs, and interfaces:
```
Good: "Customer Data", "Filter Column", "Output Results"
Bad: "Input1", "Interface 1", "Output"
```

### 4. Test Thoroughly
Test with various inputs:
- Normal data
- Edge cases
- Error conditions

### 5. Version Control
Save versions as you develop:
```
MyMacro_v1.yxmc
MyMacro_v2.yxmc
MyMacro_v2.1.yxmc
```
Workflows point to the macro file, so changing a shared macro changes every workflow that uses it the next time it runs. Release 2026.3 adds version pinning for macros inserted from the Alteryx library.

---

## Macro Organization

### File Location
Store macros in:
- Project folder (for project-specific)
- Shared network location (for team)
- Custom macro folder (for personal library)

### Adding to Tool Palette
1. **Options** > **User Settings** > **Edit User Settings**
2. **Macros** tab
3. Add folder path
4. Name the category; macros in that folder appear there in the tool palette

When you publish or share a workflow, include its macros in the package, or the other person will see a missing-macro error.

---

## Debugging Macros

### Test as Workflow
Before saving as macro:
1. Use Input Data instead of Macro Input
2. Use Browse/Output instead of Macro Output
3. Test with real data
4. Replace with macro tools when working

### Open as Workflow
Right-click macro in workflow:
- **Open Macro** - Edit the macro
- View intermediate data

### Debug Mode
Browse tools inside a macro do not show results in the parent workflow. To see intermediate data, open the macro itself and run it with sample data in the Macro Input tool, or use the debug option in the Interface Designer (Ctrl+Alt+D).

---

## Common Patterns

### Reusable Data Cleaning
```
[Macro Input]
     ↓
[Trim whitespace]
[Standardize case]
[Remove special chars]
     ↓
[Macro Output]
```

### Configurable Aggregation
```
[Macro Input]──[Summarize]──[Macro Output]
                    ↑
         [Drop Down: Group Field]
         [Drop Down: Aggregation Type]
```

### API Call Wrapper
```
[Macro Input: Parameters]
     ↓
[Build URL]
[Download]
[Parse Response]
     ↓
[Macro Output: Data]
```

---

## Quick Reference

### Macro File Types
| Extension | Type |
|-----------|------|
| .yxmc | Macro (standard, batch, iterative, or location optimizer) |
| .yxwz | Analytic App |
| .yxzp | Packaged workflow, with its macros and other files |

### Interface → Action Connections
| Interface | Common Actions |
|-----------|----------------|
| Text Box | Update Value, Update Value with Formula |
| Drop Down | Update Value, Update Value with Formula |
| List Box | Update Select tool |
| Check Box | Update Value |
| File Browse | Update Value |

---

[← Advanced Topics](./README.md) | [Next: API Integration →](02-API-Integration.md)
