## Fab - Pages: Refund Policy

Fab refund policy, opened in the system browser from the account menu ("Fab refund policy", `shellMenu.fabRefundPolicy`). The frontend calls `open_account_link` with `{ link: "fab_refund_policy" }`, next to `store_refund_policy`, `privacy_policy` and `publisher_index`. Added in 0.137. `fab_refund_policy` is a link key, not an IPC command, although the 0.137 command diff lists it. See [Account Links](../../../../Launcher/Auth/AccountLinks.md).

URL: https://www.fab.com/refund-policy?lang=:lang \
Method: GET (browser navigation) \
Auth Required: No

## Query Parameters
`lang`: UI language <br/>

Checked live for 0.137 (`200`, HTML).
