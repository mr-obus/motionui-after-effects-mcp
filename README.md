# MotionUI: After Effects MCP server for Claude Code and Codex

MotionUI is an MCP server for Adobe After Effects. Claude Code, Codex or a regular chat in the Claude desktop app use it to build compositions, animate them with MotionUI's tested animation building blocks and check the result frame by frame. Everything stays editable in your timeline, and every change is a named undo step.

The server is part of the MotionUI app for Mac and Windows, made by HIVER in Lucerne, Switzerland. The app installs the After Effects panel and connects Claude Code or Codex for you: no config file to edit and no Node.js to install.

This repository holds documentation only. The source code is private.

Website: https://www.motionui.net/help/after-effects-mcp

## Free and Pro

Claude Code and Codex can use MotionUI's basic After Effects tools without a license: comps, layers, keyframes, easing, animation presets, basic text effects, rectangle rigs and frame renders. MotionUI Pro adds file import, the Figma import, sequencing, camera moves, cursors, Proximity, Pins&Grid, Matchcut, all text effects, reference analysis, scene review and all Premiere Pro tools.

Plans: https://www.motionui.net/pro

## Tools

59 tools in the current release (MotionUI app 2.0.11, After Effects panel 1.6.24).

| Area | Tools | Plan |
|---|---|---|
| Project and status | `get_status`, `get_guide`, `list_comps`, `inspect_comp`, `save_project`, `package_project`, `render_frame`, `set_time` | Free |
| Comps and layers | `create_comp`, `duplicate_comp`, `set_comp`, `add_layer`, `set_layer`, `delete_layers`, `reorganize_layers`, `center_anchor` | Free |
| Animation | `apply_animation_preset`, `apply_easing`, `adjust_timing`, `reset_animation`, `swing_through` | Free |
| Text | `apply_text_effect` (basic effects free, all others Pro), `remove_text_effect` | Free |
| Text gradient | `apply_text_gradient` | Pro |
| Rectangle rigs | `rectangle_create`, `rectangle_convert`, `rectangle_add_null`, `rectangle_set_origin` | Free |
| Styles | `list_styles`, `get_style`, `save_style`, `delete_style` | Free |
| Sequencing | `apply_sequence`, `sequence_comps` | Pro |
| Camera and cursor | `camera_path`, `create_cursor` | Pro |
| Proximity | `proximity_create_effector`, `proximity_use_layer_as_effector`, `proximity_apply`, `proximity_remove` | Pro |
| Pins&Grid | `pins_create_rig`, `pins_animate`, `pins_update`, `pins_restyle`, `pins_controller_style`, `pins_texture`, `pins_logo_guides`, `pins_clean_layers`, `pins_remove` | Pro |
| Transitions | `matchcut_apply` | Pro |
| Figma and files | `figma_status`, `figma_context`, `figma_view`, `figma_run`, `figma_frame_from_comp`, `build_scene`, `import_file` | Pro |
| Reference and review | `analyze_reference`, `review_comp` | Pro |

## Set it up

1. Download the MotionUI app for Mac or Windows: https://www.motionui.net/getting-started
2. Install the After Effects panel from the After Effects tab of the app. In After Effects, open MotionUI from Window, then Extensions.
3. In the AI tab of the app, choose Connect next to Claude Code or Codex, or Open Claude installer for a chat in the Claude desktop app.
4. Start a new session and ask: "Inspect the active composition and list its layers. Do not change anything."

Step by step: https://www.motionui.net/guides/connect-claude-code-to-after-effects

## Clients

* Claude Code (terminal or the Code tab of the Claude desktop app)
* Codex
* A regular chat in the Claude desktop app

ChatGPT chats cannot reach the apps on your computer and are not supported.

## Compared with other After Effects MCP servers

https://www.motionui.net/guides/premiere-pro-after-effects-mcp-servers

## License

Proprietary. Part of MotionUI by HIVER. No source code is published here.
