# Introduction to Alteryx

[Home](../../README.md) > [Getting Started](./README.md) > Introduction

---

## What is Alteryx?

Alteryx is a powerful data analytics platform that enables users to prepare, blend, and analyze data without writing code. It uses a visual, drag-and-drop interface where you connect "tools" to create "workflows" that process your data.

Think of it as building a data pipeline visually - you can see exactly how your data flows and transforms from start to finish.

## Why Use Alteryx?

### Speed
Many tasks that are slow and manual in Excel, or that need complex SQL, can be done faster in Alteryx. Once you build a workflow, it can be run repeatedly with a single click.

### No Coding Required
While Alteryx supports Python, R, and SQL for advanced users, the vast majority of tasks can be accomplished through the visual interface alone.

### Repeatability
Save your workflows and run them whenever you need. Update the input data, click Run, and get updated results instantly.

### Transparency
Every step of your data transformation is visible on the canvas. A reviewer can open your workflow and follow what happens to the data, provided you annotate it well.

### Scalability
Handle datasets larger than an Excel worksheet can hold (Excel stops at 1,048,576 rows per sheet). Connect directly to databases, cloud storage, and APIs.

## Who Uses Alteryx?

- **Data Analysts** - Automate repetitive reporting tasks
- **Business Intelligence Teams** - Prepare data for visualization tools
- **Finance Professionals** - Consolidate and reconcile financial data
- **Marketing Analysts** - Blend customer data from multiple sources
- **Operations Teams** - Process and validate operational data
- **Anyone working with data** - No programming background needed

## Core Concepts

### Workflows
A workflow is your data process - a series of connected tools that read, transform, and output data. Workflows are saved as `.yxmd` files.

```
[Input Data] → [Select] → [Filter] → [Formula] → [Output Data]
```

### Tools
Tools are the building blocks of workflows. Each tool performs a specific function:
- **Input Data** - Reads files or database tables
- **Filter** - Keeps rows matching criteria
- **Join** - Combines data from two sources
- **Formula** - Creates calculated fields
- **Output Data** - Writes results to files or databases

### Canvas
The canvas is your workspace - the visual area where you drag tools and connect them to build workflows.

### Configuration Window
When you click a tool, the Configuration window shows its settings. This is where you specify what the tool should do.

### Results Window
After running a workflow, the Results window shows the output data at any point in your workflow. Click any tool to see its output.

## What Can You Do with Alteryx?

### Data Preparation
- Clean messy data (fix dates, standardize text, handle nulls)
- Remove duplicates
- Filter and sort records
- Split or combine columns

### Data Blending
- Join data from multiple files
- Append datasets together
- Look up values from reference tables
- Merge data from different systems

### Data Analysis
- Calculate summaries and aggregations
- Create running totals and rankings
- Perform statistical analysis
- Build predictive models

### Automation
- Schedule workflows to run automatically
- Process files from folders
- Send email notifications
- Update databases and reports

### Reporting
- Generate formatted reports
- Create visualizations
- Export to Excel, PDF, or other formats
- Build interactive apps

## Alteryx Products

Product names change often. This list was reviewed in December 2026; check [What's New](https://www.alteryx.com/platform/whats-new) for current names.

### Alteryx One
The umbrella platform. It includes cloud features and the Windows app that installs and launches Designer (from the 2026.1 release).

### Alteryx Designer
The Windows desktop application where you build workflows. This is what most users work with daily, and what this guide covers.

### Alteryx Server
Enterprise solution for scheduling workflows, sharing with teams, and governance.

### Alteryx Connect
Data catalog for discovering and understanding available data sources.

### Alteryx Auto Insights
Automated analytics and insights generation. The older "Classic" deployment is [scheduled to reach end of life on December 31, 2026](https://help.alteryx.com/aic/en/auto-insights-classic/prepare-data/dataset-requirements.html); the current version is part of Alteryx One.

### Alteryx Machine Learning
No-code machine learning model building.

---

## Getting Started Checklist

- [ ] [Install Alteryx Designer](02-Installation.md)
- [ ] [Learn the interface](03-Interface-Overview.md)
- [ ] [Build your first workflow](04-First-Workflow.md)
- [ ] [Understand data types](05-Data-Types.md)

---

## Key Takeaways

1. **Alteryx is visual** - Build data processes by connecting tools on a canvas
2. **No coding required** - Most tasks need zero programming knowledge
3. **Workflows are reusable** - Build once, run many times
4. **Steps are visible** - See how data transforms at each tool
5. **It scales** - Handle datasets larger than an Excel worksheet

---

[Next: Installation & Setup →](02-Installation.md)
