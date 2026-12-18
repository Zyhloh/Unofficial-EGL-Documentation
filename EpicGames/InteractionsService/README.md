# Hosts

This are some (not all) Hosts that you can access the Interactions Service from

- api.epicgames.dev

<br/>

Recommended Hosts:

- api.epicgames.dev

0.137 check (overlay `8a25a5dd...`, 2026-12-18): [Get Aggregated](Interactions/GetAggregated.md) unchanged and answered 200 live. New in overlay `8a25a5dd...`: Epic Connect message `com.epicgames.social.interactions.notification.v2` pushes score changes (`payload.interactions[] { fromAccountId, toAccountId, happenedAt, newTotalScore.total }`), used to re-sort friends; see [Connect](../../Launcher/Social/Connect.md).
