# IPC - Social

Social panel and the social bridge. Auth commands are in [Auth IPC](../Auth/IPC.md).

Args are the keys of the object the frontend passes to `invoke` (camelCase). Wrappers: `bindings-*.js` (`commands.*`).

## Social panel

| Command | Args | Purpose |
| --- | --- | --- |
| `social_overlay` | `action` | Show / hide / reload the `social` webview (`action`) |
| `get_social_overlay_defaults` | - | Default overlay URL / build |
| `social_panel_disabled` | - | Panel disabled flag |
| `social_panel_focus` | `entry` | Focus the panel |
| `social_chat_focus_self` | `signal` | Chat pop-out focus |
| `social_get_badge_count` | - | Unread badge count |
| `social_notification_actioned` | `query` | Toast action forwarded to the overlay |
| `game_invite_respond` | `senderId`, `accept` | Accept / decline a game invite |
| `debug_simulate_invite` | `invite` | Staff: fake invite |
| `social_webview_console_log` | `level`, `message` | Console forwarder of the overlay |

## Social bridge (`window.ue.social` / `ue.launcher` in the `social` webview)

| Command | Args | Purpose |
| --- | --- | --- |
| `social_bridge_get_client_token` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_version` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_friends_list` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_friend_status` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_has_third_party_accounts` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_third_party_accounts` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_third_party_friends` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_open_friend_linking` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_join_game` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_decline_game` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_set_away` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_set_online` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_online_status` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_set_show_notifications_enabled` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_is_show_notifications_enabled` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_features` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_send_intent` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_notify` | `notification` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_set_badge_counter` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_get_badge_counter` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_register_response_callback` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_register_states_listener` | `args` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_register_notification_actioned` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_register_badge_counter_update_actioned` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_show_social` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_hide_social` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_is_social_visible` | - | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |
| `social_bridge_focus_launcher` | `direction` | v1 `USocialJSBridge` method, see [Bridge](../Social/Bridge.md) |

## Added in 0.115

| Command | Args | Purpose |
| --- | --- | --- |
| `social_bridge_panel_close_requested` | - | The social panel asks to be closed (`Social.Panel.CloseRequested`) |
| `social_dock_state` | - | `{ state, width }`: seed the panel's dock state and width (per account) |
| `social_launcher_window_state` | - | `Focused` / `Unfocused` / `Minimized` / `SystemTray`, used to route social notifications |
| `social_panel_size_settled` | `width`, `reason` | The panel reports its final width after a resize |
| `social_report_notification_outcome` | `notificationId`, `action`, `reason` | Report what happened to a social notification (shown, suppressed, ...) |

## Added in 0.137

| Command | Args | Purpose |
| --- | --- | --- |
| `social_avatar_start` | `requestId`, `toastId` | Untyped. Start loading a friend's avatar for a social toast; the result comes back on `social://avatar-ready` (`{ toastId, disc, src }`), otherwise the toast keeps its type icon. Refused for an expired / claimed request or when signed out |
| `social_focus_undocked_panel` | - | Untyped. `bool`: focus the undocked social panel window if there is one (toast click); the toast falls back to `toast_focus_launcher` |
| `pending_permission_prealerts` | - | Untyped. Event ids of open microphone pre-alerts (`permission-pre-alert-event` / `permission-pre-alert-canceled-event`): before the OS asks for microphone access for party voice chat, the launcher shows "Allow microphone access" |
| `acknowledge_permission_prealert` | `eventId` | The user pressed OK on that pre-alert, so the OS prompt can follow (`Social.PreAlertAcknowledgeFailed`) |

The social overlay's `ue.common.getsignedinuser` now calls `bridge_get_social_user`, see [Auth IPC](../Auth/IPC.md).
