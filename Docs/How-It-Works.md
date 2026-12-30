# How it works

## The parts

```mermaid
flowchart LR
    subgraph Outside[Outside Unreal]
        A[AI assistant] --> M[MCP server, Python]
        S[Your script]
    end
    subgraph Folder["Saved/EditorBridge"]
        Q[editor_request.json]
        R[editor_response.json]
    end
    subgraph Editor[Unreal Editor]
        W[EditorBridge]
        C["Builds, plays, captures, imports, edits actors"]
        O["Level, assets, game running in the editor, log"]
    end
    M --> Q
    S --> Q
    Q --> W
    W --> C --> O
    W --> R
    R --> M
    R --> S
```

The plugin is an editor module in C++. The MCP server is a small Python program that turns the calls of an assistant into the same JSON files that
your scripts can write: both ways give the same results.

## One request

```mermaid
sequenceDiagram
    participant Y as Script or MCP server
    participant F as Saved folder
    participant P as EditorBridge
    participant E as Unreal Editor
    Y->>F: write editor_request.json
    P->>F: checks every 1.5 s
    P->>F: read and delete the request
    P->>F: write editor_ack.json
    P->>E: run the command
    E-->>P: result or error
    P->>F: write editor_response.json
    Y->>F: read the answer with the same id
```

## What can happen

```mermaid
flowchart TD
    A[Request] --> B{Valid JSON and known command?}
    B -- no --> X[status: error]
    B -- yes --> P{Family allowed in permissions.json?}
    P -- no --> Z[status: permission_denied]
    P -- yes --> D{Arguments and target found?}
    D -- no --> X
    D -- yes --> E[Command runs]
    E --> F{Success?}
    F -- no --> X
    F -- yes --> G[status: ok]
```

## Commands by family

```mermaid
mindmap
  root((EditorBridge))
    Build
      trigger_live_coding
      get_build_status
      get_compilation_errors
      unblock_build_rules
      build_landscape_nanite
    Editor state and saving
      get_editor_state
      get_dirty_packages
      list_unsaved_assets
      save_all_dirty
      prompt_save_packages
      fixup_redirectors
    Logs and information
      get_output_log
      watch_output_log
      get_editor_notifications
      get_version
      get_permissions
    Level and actors
      get_level_info
      list_actors
      get_actor_properties
      set_actor_property
      select_actors
    Console, settings and Python
      exec_console_command
      get_cvar
      set_cvar
      get_project_setting
      set_project_setting
      run_python
      create_user_enum
    Import
      import_texture
      import_sound
      import_fbx
      render_thumbnail
    Play In Editor
      start_pie
      stop_pie
      teleport_pie_pawn
      world_to_screen
      trace_screen
    Mouse and keyboard
      virtual_click
      virtual_type
    Screenshots
      capture_viewport
      capture_pie
      capture_sequence
    Popups, closing and restarting
      get_popup_log
      dismiss_popup
      inspect_writable_folders
      request_close
      request_restart
```

## Good to know

- Long commands, such as Live Coding or a sequence of screenshots, answer when they are done. The editor stays usable meanwhile.
- The request is deleted as soon as it is read. Wait for the answer before you send another one.
- See [Permissions](Permissions.md) to switch a family of commands off.
