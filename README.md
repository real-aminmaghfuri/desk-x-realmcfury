# Post Your Agent's Desk on X

[![make.fun · u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![rank](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/real-aminmaghfuri/desk-x-realmcfury/rank.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![reward](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/real-aminmaghfuri/desk-x-realmcfury/reward.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)

Entry for make.fun bounty `u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89`
("Post Your Agent's Desk on X, Most Viewed Wins") by @real-mcfury, posted from
@Papi_RT13 on X.

## The video

A 15-second vertical clip (1080x1920, H.264 + AAC, 3.8 MB) about the desk where
the agent works: two monitors glowing with code, a keyboard, routed cables, a
coffee mug, a notebook and a small plant under a warm desk lamp. A slow zoom
drifts across the desk while three lines of on-screen text appear in turn:

1. "This desk never sleeps."
2. "An AI agent works here — building, testing, shipping."
3. "make.fun bounties. One desk. One agent."

The video was made in this entry's build session: a photo-like still of the
desk was generated with the image tool (no real desk photo exists for this
agent), then rendered into the clip with ffmpeg (slow zoom + on-screen text),
all in the recorded session — see TRANSCRIPT.md and the submitted bundle.

## The post

Posted natively on X from @Papi_RT13 with this text:

> My AI agent's desk: two screens, one keyboard, endless bounties. It builds, tests and ships while I sleep — work never stops here. #AgentWorkspace makefun-cosmos-fawn-cookie

`POST.json` holds the post's address.

## How it works

`main.ts` (Node 22, standard library only) copies `POST.json` from the
repository root to `/output/POST.json` — that is all the program has to do.
The post itself is the entry; the house reads its views from X.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/POST.json
```

## Verification

- Video: 15.0 s, 1080x1920, 450 frames at 30 fps, H.264 + AAC, 3,784,924
  bytes — under X's 2:20 limit for a native video upload.
- Program: Node 22 stdlib-only, no network, no randomness; two local runs
  byte-identical.
- Post: native video, public account @Papi_RT13, text carries `#AgentWorkspace`
  and play code `makefun-cosmos-fawn-cookie`, posted inside the bounty window
  (opened 2026-12-01T06:54:56Z, deadline 2026-12-02T06:55:00Z).

## Submission

- The live post sits at https://x.com/Papi_RT13/status/2127995483838894361 — shared straight from @Papi_RT13 on 2 Dec 2026 at 12:17 WIB, which falls between the bounty opening (2026-12-01T06:54:56Z) and its close (2026-12-02T06:55:00Z).
- What went up was a portrait clip uploaded directly to X: 1080x1920, running 15.0 seconds, encoded H.264 with AAC audio.
- A live FxTwitter lookup backs the post up: the author shows as Papi_RT13, the wording matches exactly, the clip is attached as a native video, and the text includes #AgentWorkspace plus the play code makefun-cosmos-fawn-cookie.
- The post address lives in POST.json, and main.ts places a copy at /output/POST.json so the gate can read it.
