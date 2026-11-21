# YouTube Enhance Hybrid FastStart

Independent Surge module based on Maasea and zhaomo08. **Candidate channel: v1.1** (2026-11-22). This is an experimental release, not a claim that all ads are blocked.

## Install

Copy the following module URL into Surge's module installer:

```
https://raw.githubusercontent.com/zy5015/youtube-enhance-hybrid/main/modules/YouTube.Hybrid.Candidate.sgmodule
```

Enable only one YouTube filtering module. The module pins both scripts to an immutable Git commit. No local server or separately installed JS is required. To get new candidate releases, update the installed remote module, then refresh its external resources. Always verify resource readiness before use.

## Rollback / upstream alternative

Original zhaomo08 module: https://raw.githubusercontent.com/zhaomo08/youtube-surge-modules/main/modules/YouTubeAd.Enhance.optimized.sgmodule

Disable the candidate first, then enable the upstream module. It can still miss feed ads; there is no certified stable Hybrid release yet.

## Evidence and limitations

The candidate adds exact typed browse-card EML matching for five dedicated feed-ad layouts. It preserves framework update fields, request behavior, background playback and PiP handling. 17 captured complete browse responses had identical output to v1; 28 synthetic assertions passed. No actual visible leaked sponsor card was present in those captures; field effectiveness requires real-device validation. Faster first-frame playback is not established. The body-free JSC log_event setting is retained from v1, with unresolved compression and long-term memory compatibility questions.

The inherited request script uses a third-party init-stream.maasea.workers.dev service for some encrypted playback requests. The service may receive playback-related URL/key data; review the source and use only if acceptable.

## License

Apache-2.0; see LICENSE and NOTICE.md. Scripts retain upstream attribution. No private traffic logs, proxy credentials or personal configurations are published.
