# Client: Ana Calin (How We Grow) · The Exit Plan

> **Fresh chat about Ana's pages?** Read `playbook/HANDOFF-pages-chat.md` in `seeeadd/2026-ana-calin` first (Nov 9 to
> 22: the site as it is now, the shared video player, loading states, phones, Kit and the Sheet, open items).
>
> **Older context:** full context of the Oct 25 to Nov 8 main chat (pages, repos, rules, preferences, the waitlist, open items, mistakes to avoid) is `playbook/HANDOFF-main-chat.md` in `seeeadd/2026-ana-calin`, branch `claude/quirky-franklin-etidvi`; the evidence is `playbook/transcripts/` there.


## Facts (check before using; the newest copy doc wins)

- **Event:** The Exit Plan, a free 3-day live event on Zoom.
  - **Dates:** Tue Dec 8 to Thu Dec 10, 2026.
  - **Time:** 12:00 pm New York (5:00 pm London, 7:00 pm Greece, 9:00 am Los Angeles).
  - **Length:** about 90 minutes a session.
- **VIP deadline:** VIP closes when Day 2 ends, Wed Dec 9, 1:30 pm New York (Sean, Nov 9). It is real: the VIP page and the free
  confirmation close themselves at that minute. Never show an earlier, fake deadline for urgency.
- **Her people:** mostly 30 to 50, busy, many with a job (Sean, Nov 9: "these peeps are 30-50s"). Big type, plain
  words, one obvious action per step, nothing they have to hunt for.
- **Ana:**
  - about 80,000 readers; $1.4M from workshops and programs; 0 sales calls; 16,907 buyers;
  - lives in a village in Greece, works about two hours a day;
  - her first workshop sold two copies.
- **Proof (always labelled "from Ana's past challenge, results vary"):**
  - Jill Hart, $3K in a month from about 300 readers;
  - $3,200 from 547 subscribers;
  - $2,400 from 198.
  - Do not use the old "47 of 300" or "$47" stories.
- **The gift:** the Exit Number calculator (`/exit-number/`), unlocked by 7 survey questions. It's a planning tool,
  not a prediction.
- **The prize:** five 1:1 sessions, drawn from people still live at the end of Day 3.
- **VIP:** $67 once:
  - lifetime recordings;
  - a private WhatsApp group during the event;
  - the live group review;
  - the Offer Clarity Sprint.
- **Program:** The Exit Lab.
- **Where she shares (Dec 1):** her Substack (How We Grow: posts, Notes, chat, Lives with Write · Build · Scale) and Kit emails, not Instagram first. Shareable assets are made for email and Substack; IG is an extra.
- **Kit (email):** Ana's account "Substackulous". The site's Kit API (sign-ups, waitlist, survey, VIP tags, live counter)
  only works while the account is paid. Nov 17 to 21 it was unpaid, Kit blocked the API and every sign-up logged "error
  401" in the Sheet's Kit column (the Sheet kept them all); Ana paid and it came back. If the Kit column shows 401, check
  Kit billing first. Health check (read-only): `/api/ana-feed/` returns a number for `count`.
- **Headline (Nov 14, Ana’s last word):** "If I Wanted to 5x My Salary in 2027, Here’s What I’d Build First." under "My Newsletter Business Has Made $1.4M." (Ana: "this makes people curious"). No "earn"; keep "to". Link preview, meta and og must match it.
- **No quitting language** (Ana, Nov 13): no "leave your job", "quit", "side hustle", "leaving date"; "replace my
  salary" and "5x my salary" are fine.
- **Messages to Ana** (Sean forwards them): short, plain, what happened and what she needs to do. No "quick heads up".
- **Ana’s video stills:** she cares how she looks in the still. Pick a frame where she smiles with eyes open (phone stills: registration 152.5 s, VIP 29.0 s, confirmations 61.0 s), never the first frame by default.
- **Ana’s Offer Flow** (free AI tool, linked from both confirmation pages): https://www.monetisesubstack.com/ana-ai-offer-flow (Sean, Nov 14).
- **Site:** https://exitplan.howwegrowtoday.com · **repo:** seeeadd/2026-ana-calin · **work branch:**
  `claude/quirky-franklin-etidvi`.

## Brand

- **Colours:**
  - sunflower `#FFD400`, hot pink `#F72585`, warm ink `#1A1412`;
  - greys `#3D332E` and `#7A6A60`;
  - cream paper `#FFF8EE`;
  - tints: blue `#BFD7EC` / `#9DBEDD`, pink `#FFC6DE`, yellow `#FFE27A`.
  - Use yellow and white as the base with colour in shapes; never whole yellow backgrounds or muddy greys.
- **Type:**
  - Instrument Serif for headlines and pulled lines;
  - Manrope for everything read, numbers and small labels;
  - Nothing You Could Do for handwritten notes;
  - Meddon for her signature (traced, written in ink, page pink).
- **Marks:**
  - the sunflower smiley (inline SVG symbol `#sf`, Christmas version `#sfx`);
  - the How We Grow wordmark `img/how-we-grow-wordmark.png`;
  - the cartoon Ana `img/fav/header-ana.png` (VIP version with a crown and pink);
  - the Exit Number calculator logo `img/exit-number-calculator-logo.svg`.
- **Her world:**
  - Greek village: whitewash, blue shutters, bougainvillea, terracotta, olive, sunflowers in pots;
  - coffee, letters and envelopes;
  - her own big paintings (pink, turquoise, a plant in an orange pot);
  - her toddler.
- **Her look (Nov 3):** bolder than first assumed. Copper-red hair, red lips, feminine confident outfits (mauve satin
  wrap top). Not "blue mommy colours".
- **Art style:**
  - now: her own big paintings (loose pink and turquoise, a plant in an orange pot) and a simple flat sunflower
    cartoon; warm, hand-made, a little naive;
  - rating: real but thin, so it's elevated in the same direction: the painted look (graphics §3b), with watercolour,
    gouache, pencil, more shadow, texture and detail ("a bit too simple, elevate it");
  - made by Claude with the paint engine; Gemini only for her photos and sometimes badges.
  - product photos (Dec 5, Sean): the offer's parts photographed as real objects in Gemini (a day pad, the marked
    printout, a kraft Vault box, a spiral workbook, the certificate in an envelope, real devices in hand), always
    from Claude's exact designs attached; the pack is `assets/offer/GEMINI-PHYSICAL-dec5.md` in her repo. The kit
    photo carries "Shown as objects so you can see it all at once. Everything in The Exit Lab is online."
- **Voice:** first person, warm, plain, a little dry ("Very efficient."). No hype, no scolding, no pressure. No em
  dashes.

## Assets

- **Photos:**
  - `img/real/ana-studio.webp` (newest, painting wall);
  - `img/real/ana-real-*` and `ana-live-*` (her Shorts stills);
  - `img/ana-cabin-3.webp` (First Class);
  - `img/ana-hat.webp`.
- **Originals:**
  - YouTube Short 6AV65yCJNzU (painting wall);
  - Short vxGJ8TjtnC4 (kitchen).

  YouTube's stills are at `i.ytimg.com/vi/<id>/maxres1.jpg` (and `2`, `3`, `default`); the sharp centre is 405 x 720.
- **Painted pieces:** about 90 in `img/vip/paint/`, including:
  - door, window and shutters, laptop, phone, coffee, pencil, planner, envelope, seal, chairs, table, notes,
    stamps, petals;
  - the Christmas set;
  - `ana-frame`, her picture frame;
  - `ana-painting-sticker.svg`, her painting as a sticker.
- **Slides:** `img/slides/day1a..day3b.webp` (redacted teaser slides), `s1..s6`.
- **Sean's mixed media:** `tools/film/tex/` (paper, linen, kraft, dot-grid, Greek windows and doors), `tools/film/cut/`
  (stickers, torn strips, hands, stamps, string lights).

## Pages

| path | page |
|---|---|
| `/` | registration |
| `/vip/` | VIP upsell |
| `/confirmed/` | free confirmation |
| `/vip-confirmed/` | VIP confirmation |
| `/program/` | The Exit Lab |
| `/exit-number/` | calculator |
| `/waitlist/` | early-invite waitlist (same headline as registration) |
| `/join/` | The Exit Lab, short offer page |
| `/built-for-you/` | Built For You, the $3,000 one-click upsell after the Lab (10 places, Dec 9) |
| `/welcome/` | Exit Lab welcome; the ThriveCart success page after the upsell's Yes or No |

**Checkout (Dec 9).** The Exit Lab sells on ThriveCart again (https://creatingowners.thrivecart.com/the-exit-lab/, Ana fixed it Dec 9; Stripe links were the stopgap Dec 8). The success page stays /welcome/; Built For You is an upsell in the Exit Lab funnel on our custom page with ThriveCart's embed, which is what makes it one-click.

State of each page at Nov 22: `playbook/HANDOFF-pages-chat.md` section 3. Confirmation pages: `pages/confirmation-pages.md`.

## Videos

- **Fresh chat about her videos?** Read `playbook/HANDOFF-video-chat.md` in `seeeadd/2026-ana-calin` first, then
  `tools/film/VIDEO-KIT.md` there. Every message Sean sent in the video chats is in
  `playbook/transcripts/video-chat-digest-2026-11-04_to_11-09.md`.
- **Hosting:** every page plays from Wistia through `assets/wistia-vsl.js` (laptops: an 8 s silent preview loops, a press
  restarts with sound; phones: a chosen smiling still until the tap, a play button in the "Tap for sound" pill placed
  below her face, a "Watch full screen" button). Never commit video files.

  | page | desktop | phone | phone still | pill |
  |---|---|---|---|---|
  | registration | 995puecipz | z5mv5t5sf5 | 152.5 s | 71% |
  | VIP | qkrlqlwwcr | h1acvjpuks | 29.0 s | 65% |
  | both confirmations | 7fe006bo2z | vy4l2af396 | 61.0 s | 82% |

  (Older ids, no longer on the pages: VIP 5j7jxvhlbz / t0jit9k8nm, confirmation 6pvi8h65h5 / 37zb9ef3zj.)
- **Registration video:** 1560x1008 and 1080x1920, 3:12, delivered at 1.25x (2:34). Coast, her studio and her desk room.
  The sunflower is on screen throughout. The close is "LIVE on Zoom" with a hold.
- **VIP video:** made with the kit (`tools/film/videos/vip/`), 1.2x (1:23). The sunflower wears a king crown. Sean redrew
  the page door after it was published; a matching opening is rendered but not live.
- **Confirmation video:** made with the kit (`tools/film/videos/confirm/`), 1.1x (1:08), Ana's default speed now. Real page
  pieces as cut-outs, Sean's calendar (private bits blurred, New York times), WhatsApp and Gmail mockups, her live part in a
  Zoom window. Delivered Nov 10 for Wistia.
- **Her world for video:** the painted Greek bay (hills, white village with a blue dome, sea, a sailboat), her studio
  (pink velvet chair, her pink and turquoise plant painting, a white cabinet with brushes, fluted oak wardrobes) and her
  desk room (an oval travertine desk, ranunculus in ribbed glass, a leaning mirror). The bay as a clean picture is
  `~/AnaVideo/out/ana-bay-area.png`, with a transparent-sky version alongside.
- **Sound:** effects in `~/Downloads/ana calin sound effects/` (ship bells, small bell, door, wind chimes, ink stamp,
  pen, kalimba, marimba, typewriter, key ring, run on wood, clock, mouse click, calm sea). Music: "Each Day Gets Better"
  by John Legend at the opening and close only. Sean accepts the licence risk; the effects' licences are his to check.
- **Audio cleaning:** Sean makes Adobe Enhance V2 (base) and V1 (word swaps). Her accent reads to speech-to-text as
  "life" for "live", "roof" for "proof", "Kalin" for "Calin"; that isn't damage.
- **Open:** she says "less than 300 people on her email list" while Jill's note says "300ish audience". Ask before
  reusing that line.
- **Live webinar slides (Day 1 finished Nov 23, 2026):** the design system, Sean's slide taste, the build kit and the
  Canva pipeline are in seeeadd/ah-launch-library `clients/ana-calin/design/DESIGN_SYSTEM.md`; the Day 2 designer gets
  `DESIGNER_GUIDE.md` and `DAY2_PROMPT.md` there. Three recurring painted characters (Writer; New teacher = the
  writer's colleague; Parent, a man) live in Ana's repo `tools/paint/slides/`.

- **Page kit (Dec 2).** New Ana pages load `assets/ana-kit.css`, generated by `tools/offer-pages/kit.py` from the approved registration and VIP pages' own CSS (header with countdown, sunflower buttons, notebook, recap, wall of wins, VIP item bands, order card, letter, footer village). Add a component there instead of restyling a lookalike. Asset links carry a content hash (`build.py`) so a change is never hidden by a cached copy.
- **Where her testimonials live (Dec 2).** Ana's Testimonial.to space: public wall https://testimonial.to/how-we-grow/all (90 cards). Some cards (Jessy's, Oct 2025) are only in her private dashboard; each card there shows the person's avatar and the link to the original comment. Ask Ana for a photo from there before guessing.

- **ThriveCart Exit Lab checkout (Dec 9):** product 7 "The Exit Lab", $1,500 or 2 x $850, Stripe, creatingowners.thrivecart.com/the-exit-lab/. Two order bumps stay visible on it, always: "One private 1:1 session with Ana" ($997) and "6 Live interviews with Substack co-founder & Bestsellers" ($600). Ana gives both free as the 48-hour Head Start bonus; the bumps are there so buyers see they are real and that people pay for them otherwise. Never remove or hide them when touching the funnel. The Exit Lab is also sold as an upsell ("Upsell - Exit Lab 1200") after the Sprint, "What do I even sell?" and the Substack Challenge.
- **Built For You terms (Sean, Dec 9):** no refunds (say nothing about a guarantee on the page); the $997 1:1 price may be shown as a price anchor; no Ana video for now; the page need not be hyper-specific (roadmap at the level of the Lab weeks, no team delivery dates). Flodesk connects natively in ThriveCart (Integrations); confirmation emails = ThriveCart Automation adds the buyer to a Flodesk segment, a Flodesk workflow sends the email.
- **No client names (Sean, Dec 9: "no dont name").** Never name After Harvest clients on Ana's pages or emails. Team credibility stays general: experts, many creators, backend for some of the biggest creators in the space; no counts, no revenue.
- **What the team may claim on Ana's pages (Sean, Dec 9):** the team made her webinar slides, ran the live days and wrote her launch emails (with the pages), and works full time. Still unconfirmed: whether we take buyers off the pitch emails in the buyer's own tool and test-buy the checkout we build (keep those as general practice until Sean says yes).
- **Built For You scope (Sean, Dec 9, after Ana's video):** Ana stays Feb to Jul (six months). The team also does domain setup, course setup, meeting scheduling and welcome pages, on top of the sales page, checkout, thank-you page and sales emails.

- Revenue figure: write "$1,400,000+" in full, never "$1.4M" (Sean, Dec 16).
- /exit-lab/ hero eyebrow stays "Join Me in January" (Sean, Dec 16).
- Audience skews older: body copy 18 to 21px, weight 500, near-black; no light-grey small text (Sean, Dec 16).
- 2026-12-16 (Ana, site): Ana asked that all the old entry pages send latecomers to /exit-lab. Live: /, /index.html, /join, /program (+ -v6/-v8 copies), /v1, /v2, /waitlist, /vip, /partner all 307 to /exit-lab/ (vercel.json, UTMs kept). Kept live: /welcome, /built-for-you, /replays + replay pages, /confirmed, /vip-confirmed, /zoom, /google-calendar, /exit-number, /2027. Redirects are temporary (307) so they can be undone by editing vercel.json.
