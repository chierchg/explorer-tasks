<div align="center">
  <h1>
    <img src="./media/icon.png" width="64" align="center" alt="Explorer Tasks logo" />
    Explorer Tasks
  </h1>

  <p>View and run tasks directly from the Explorer tab in VS Code.</p>

  <p>
    <a href="#features">Features</a> |
    <a href="#task-controls">Task controls</a> |
    <a href="#toolbar-actions">Toolbar actions</a> |
    <a href="#organize-tasks-into-groups">Task groups</a> |
    <a href="#task-icons">Task icons</a>
  </p>

  <img src="./media/explorer-tasks.png" width="300" alt="Project tasks directly in the VS Code Explorer" />
</div>

## Features

- Show tasks defined in `tasks.json` in their original order.
- Run and stop tasks with a single click.
- Hide individual tasks or reveal hidden tasks.
- Group tasks using ` / ` in their labels.
- Customize task icons and colors.
- Create a starter `tasks.json` configuration when none exists.
- Add a ready-to-edit task from the Tasks panel.

See the [VS Code Tasks guide](https://code.visualstudio.com/docs/editor/tasks) for more information about tasks and their configuration.

## Task controls

- Click an idle task or its inline **Play** button to run it.
- Click the Stop action to terminate a running task.
- Click the Edit action to open its definition in `tasks.json`.
- Click the Hide/Unhide action to hide or reveal a task in the view.
- Hover over a task to inspect its details.

*Remarks:*

1. Task labels must be **unique within each workspace scope.** A task with a duplicated label is disabled until it is renamed.
2. If a running task is renamed or removed, its original label remains visible with a Stop action until the execution ends.
3. The Hide action adds `"hide": true` to the task definition in `tasks.json`, while the Unhide action removes it. You can hide or unhide tasks by editing `tasks.json` directly.


## Toolbar actions

- Create a new `.vscode/tasks.json` file if none exists.
- Switch between click-to-run and click-to-select modes.
- Switch between Flat View and Tree View when groups exist.
- Expand or Collapse groups in Tree View.
- Show hidden tasks if any exist.
- From the `…` menu:
  - Add a shell task.
  - Add an input template.
  - Reload the task list.
  - Open `tasks.json` file.

The task lock, view mode, and group expansion are saved in workspace settings. VS Code stores these in `.vscode/settings.json` for a folder, or under `settings` in a `.code-workspace` file.

## Organize tasks into groups

- Separate parts of a task label with ` / ` to create folders. 
- Use multiple ` / ` separators to create nested folders.
- Groups appear where their first task occurs, and tasks within each group preserve their order from `tasks.json`.
- Labels without ` / ` remain at the root. 
- Ordinary slashes and colons are treated as part of the label.

**Important:** Use the complete label when referencing a task in `dependsOn` or `preLaunchTask`.

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Test",
      "type": "shell",
      "command": "npm test"
    },
    {
      "label": "Build / Development",
      "type": "shell",
      "command": "npm run build"
    },
    {
      "label": "Build / Production",
      "type": "shell",
      "command": "npm run build:production"
    }
  ]
}
```

## Task icons

- Tasks use a neutral gear icon by default. 
- Add an `icon` object to a task to use any valid [Codicon ID](https://microsoft.github.io/vscode-codicons/dist/codicon.html).
- Optionally set a [theme color](https://code.visualstudio.com/api/references/theme-color) for the icon.
- While a task is running, a running indicator temporarily replaces its configured icon.

```json
{
  "label": "Build",
  "type": "shell",
  "command": "npm run build",
  "icon": {
    "id": "package",
    "color": "charts.blue"
  }
}
```

Useful theme colors for task icons include:

```json
"color": "charts.blue"
"color": "charts.green"
"color": "charts.yellow"
"color": "charts.orange"
"color": "charts.red"
"color": "charts.purple"
"color": "charts.foreground"

"color": "terminal.ansiBlue"
"color": "terminal.ansiGreen"
"color": "terminal.ansiYellow"
"color": "terminal.ansiRed"
"color": "terminal.ansiMagenta"
"color": "terminal.ansiCyan"
"color": "terminal.ansiWhite"
```
