# MotionUI: After Effects MCP server for Claude Code and Codex

MotionUI is an MCP server for Adobe After Effects. Claude Code, Codex or a regular chat in the Claude desktop app use it to build compositions, animate them with MotionUI's tested animation building blocks and check the result frame by frame. Everything stays editable in your timeline, and every change is a named undo step.

The server is part of the MotionUI app for Mac and Windows, made by HIVER in Lucerne, Switzerland. The app installs the After Effects panel and connects Claude Code or Codex for you: no config file to edit and no Node.js to install.

This repository holds documentation only. The source code is private.

Website: https://www.motionui.net/help/after-effects-mcp

## Free and Pro

Claude Code, Codex and a chat in the Claude desktop app need MotionUI Pro for every After Effects tool, except `get_status`. Without a license, the MotionUI panel still works for animating by hand, with easing curves, animation presets, rectangle rigs and seven text effects.

Plans: https://www.motionui.net/pro

## Tools

77 tools in the current release (MotionUI app 2.0.20, After Effects panel 1.7.1). All of them need MotionUI Pro, except `get_status`.

| Area | Tools |
|---|---|
| Project and status | `get_status`, `get_guide`, `list_comps`, `inspect_comp`, `save_project`, `package_project`, `set_time`, `close_viewers` |
| Comps and layers | `create_comp`, `duplicate_comp`, `set_comp`, `delete_comp`, `precompose`, `add_layer`, `set_layer`, `duplicate_layer`, `delete_layers`, `reorganize_layers`, `center_anchor`, `set_layer_time`, `set_masks`, `set_markers` |
| Animation and timing | `apply_animation_preset`, `apply_easing`, `adjust_timing`, `reset_animation`, `swing_through`, `apply_sequence`, `sequence_comps`, `mark_beats` |
| Text | `apply_text_effect`, `remove_text_effect`, `apply_text_gradient` |
| Effects and expressions | `list_effects`, `add_effect`, `set_expression`, `inflate_shape` |
| Rectangle rigs | `rectangle_create`, `rectangle_convert`, `rectangle_add_null`, `rectangle_set_origin` |
| Grids | `grid_create`, `grid_edit`, `grid_proximity` |
| Camera, cursor and tracking | `camera_path`, `create_cursor`, `track_point` |
| Proximity | `proximity_create_effector`, `proximity_use_layer_as_effector`, `proximity_apply`, `proximity_remove` |
| Pins&Grid | `pins_create_rig`, `pins_animate`, `pins_update`, `pins_restyle`, `pins_controller_style`, `pins_texture`, `pins_logo_guides`, `pins_clean_layers`, `pins_remove` |
| Transitions | `matchcut_apply` |
| Styles | `list_styles`, `get_style`, `save_style`, `delete_style` |
| Figma and files | `figma_status`, `figma_context`, `figma_view`, `figma_run`, `figma_frame_from_comp`, `build_scene`, `import_file` |
| Cutting out a person (Mac only) | `cutout_subject` |
| Rendering, reference and review | `render_frame`, `render_video`, `analyze_reference`, `review_comp` |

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
