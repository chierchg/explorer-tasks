# Development and release

This document describes how to develop, test, and release the extension.

## Install dependencies

From the repository root:

```sh
npm ci
```

The extension uses `jsonc-parser` at runtime to preserve comments and formatting
when hide/unhide actions edit task definitions. Packaging must include this
dependency; verify it appears in the VSIX file list.

## Develop and test

Press `F5` to launch the Extension Development Host. It opens `test-workspace`, which contains tasks for manually exercising the extension while loading the extension code directly from this repository.

After changing JavaScript in `src/` or manifest contributions, close the Development Host **or** run **Developer: Reload Window** in the Development Host. Installing a VSIX is not required during development.

Run the automated checks with:

```sh
npm run check
npm test
```

Before completing a release, manually verify:

- Clicking an idle task runs it in click-to-run mode.
- Clicking the inline **Run** button runs it in click-to-select mode.
- Clicking the inline Stop action stops a running task.
- The Modify action opens the correct task definition without selecting text.
- Running state updates for tasks started inside and outside the extension.
- Task details appear in tooltips.
- Per-task hide/unhide and the conditional show-hidden control preserve JSONC formatting; revealed hidden tasks are visually deemphasized and running hidden tasks remain visible until their final execution stops.
- Nested ` / ` groups, expansion controls, and flat/tree switching work.
- View controls appear only when grouped tasks exist and show the correct icons.
- Editing `tasks.json` refreshes the view.
- Workspace and folder tasks retain their expected order in a multi-root workspace.

### Add and run task configuration fixtures

The default debug launch opens `test-workspace` with its sample folder tasks. Use a fixture when you need to reproduce a particular configuration, such as a workspace that defines inputs before it defines any tasks.

The Extension Development Host uses the folder or workspace opened by the launch configuration. In a folder window, **Add Task** writes to `.vscode/tasks.json`. In a window opened from a `.code-workspace` file, it writes to that file. VS Code can still list tasks from any folders included in the workspace.

1. Put the fixture under `test-workspace/fixtures/`. For folder-level tasks, create a fixture folder with its own `.vscode/tasks.json`. For workspace-level tasks, put the task configuration in a `.code-workspace` file and point its `folders` entries at the folders needed for the test. Use an isolated folder if the test needs to start without folder-level tasks.
2. In [`.vscode/launch.json`](.vscode/launch.json), copy the **Run Explorer Tasks** configuration, give it a descriptive name, and change its second argument to the fixture folder or `.code-workspace` file. Keep the `--extensionDevelopmentPath` argument so the host loads the code from this checkout.
3. Select the new configuration in **Run and Debug** and press **F5**. Run the relevant **Explorer Tasks** command in the Extension Development Host and inspect the fixture file if the command edits it. Restore the fixture to its starting state before repeating an edit test.

For example, **Run Explorer Tasks (Workspace Inputs Without Tasks)** starts with an empty task list. Run **Explorer Tasks: Add Task** from the Command Palette and check that the new task, the original `environment` input, and its comment are all present in the workspace file.

## Build the VSIX

Run either the **Build package** task or:

```sh
npm run package
```

Packaging runs the syntax check and regression suite before writing
`dist/explorer-tasks.vsix`. Package contents are controlled by `.vscodeignore`.

For the final smoke test, install that file with **Extensions: Install from
VSIX…**, reload VS Code, and repeat the critical manual checks.

## Prepare a release

1. Move the entries from **Unreleased** in `CHANGELOG.md` under the new version
   heading and commit all release changes. `npm version` requires a clean Git
   working tree.
2. Run **Regression tests** task.
3. Run **Increase version** task and select `patch`, `minor`, or `major`. This
   updates both `package.json` and `package-lock.json`, creates a version commit,
   and creates the corresponding `v<version>` Git tag.
4. Run **Build package** task to create the VSIX file for publication.

The version commit and tag are local until pushed, so they can be corrected before the release leaves the machine. If the version commit is amended, move its tag to the amended commit with the command reported by **Push release** before trying again.

## Publish

1. Upload `dist/explorer-tasks.vsix` through the
   [Marketplace publisher management page](https://marketplace.visualstudio.com/manage).
2. Run **Push release** task to push the current branch and its annotated version
   tag to `origin`. The task verifies that the tag for the version in
   `package.json` points to `HEAD`, then pushes the branch and that tag atomically.
   It also establishes the upstream for a new branch.

> [!NOTE]
> A normal `git push` does not push tags. If that happens, push the annotated local version tag with
>
> ```sh
> git push origin --follow-tags
> ```
