# AI Studio Demo

မြန်မာလို AI chat demo ပါ။ ကိုယ့် Gemini API key ကိုယ်ထည့်သုံးရတဲ့ (BYOK) static web app ဖြစ်ပါတယ်။

**Live:** https://hanhtun34.github.io/ai-studio-demo/

## သုံးနည်း

1. [Google AI Studio](https://aistudio.google.com/apikey) မှာ အလကား Gemini API key ယူပါ။
2. Demo ကိုဖွင့်ပြီး Settings မှာ key ထည့်ပါ။
3. Nova သို့မဟုတ် character တစ်ခုခုနဲ့ စကားပြောပါ။

## Privacy

- Server မရှိပါ။ Key နဲ့ chat တွေက သင့် browser `localStorage` ထဲမှာပဲ သိမ်းထားပါတယ်။
- မေးခွန်းနဲ့ chat history ကို Google Gemini API ကိုပဲ တိုက်ရိုက်ပို့ပါတယ်။
- Shared/public computer မှာ သုံးပြီးရင် Settings ထဲက key ကို ဖျက်ပါ။
- ပိုစိတ်ချရအောင် Google Cloud Console မှာ key ကို HTTP referrer `https://hanhtun34.github.io/*` နဲ့ ကန့်သတ်ထားနိုင်ပါတယ်။

## Deployment

Single `index.html` ဖိုင်ပဲ ဖြစ်လို့ GitHub Pages သို့မဟုတ် static host တိုင်းမှာ တင်လို့ရပါတယ်။ Build မလိုပါ။

## License

MIT — [LICENSE](LICENSE) ကြည့်ပါ။

## v6 upgrade (2026-12-20)
- App opens straight to main chat list — **no login-first**. Sync account login (email/password, zero-setup embedded Supabase URL + publishable/anon key) lives in Settings, optional; after login chats sync down. Gemini key entered in Settings, stored locally only, never committed.
- Added: `/btw` side-question panel (does not pollute main history), background-work sidebar panel, Live Voice (device speech recognition my-MM + device TTS; not true realtime audio), optional App Lock PIN + separate Hidden PIN setup (hashed locally).
- Already present: multi-chat, 8-model picker, streaming, system prompts, hidden chats, export/backup JSON, Supabase sync + E2E encryption (PBKDF2/AES-GCM), Decision tool, voice typing/read-aloud, PWA.
- Static limits: no server scheduler (Life/Auto background only while app open), no push notifications, no true realtime voice, Gemini key must be entered per browser.

## v7 Space-parity (2026-12-20)
- Profile name (default "han", editable in Settings → Profile) shown at top header with avatar.
- Avatar photo upload with drag/zoom crop preview, saved as 512×512 JPEG locally; animated character gallery (10: dragon, robot, cat, fox, owl, astronaut, knight, mage, panda, ghost) shown animated at top.
- Settings redesign: labelled group cards, search, jump chips with active state, ~44px touch targets, readable Burmese labels.
- No Gemini key embedded; Supabase publishable/anon key only.

## v8 Space-parity (2026-12-20)
- «အဆင့်မြှင့်မှုများ» hub with 7 upgrades: chat tags + filter chips, message bookmark + note with list/search, prompt template gallery (20 built-ins + own templates), usage dashboard (per-key graph, 7-day chart, quota reset 14:30 Yangon countdown), compare two models with winner pick + scoreboard, voice note → text (record/upload, Gemini transcribe, insert into composer), scheduled prompt (runs only while app is open — no server, honest limit stated in-app).
- Colourful full-colour animated avatars (10 characters, gradients + animations).
- Existing features/data handling untouched; no Gemini key embedded; Supabase publishable/anon key only.

## v9 fix (2026-12-20)
- Fixed critical breakage: v6/v7/v8 layers had been inserted inside a JS string (`</body>` in print-export code), corrupting the main script so the app was unusable. Layers moved to end of body, duplicate v6 removed, all 7 inline scripts pass `node --check`.
- Added ✍️ စာရေးဆရာ Editor (myanmar-text-editor skill): 4 levels (အမှားစစ်/အနည်းငယ်ပြင်/ပြန်ရေး/အသံနေအသံထား), edited text copy-alone + separate change list.

## v10 Space-parity (2026-12-20)
Single «နောက်ထပ်» hub consolidating အဆင့်မြှင့်မှုများ (7 upgrades), စာရေးဆရာ Editor, /btw, Live Voice, background work; scattered floating buttons hidden. Honest web limits stated in-app (scheduled only while open, turn-based voice, no push).

## v11 UI/UX audit (2026-12-20)
Phone layout fixes: 44px tap targets, bottom-nav labels ≥11px, floating «နောက်ထပ်» clear of composer/bottom-nav + hidden while keyboard open, safe-area sheet padding, long Burmese text/code/table overflow handling, 16px form inputs (no iOS zoom), readable empty states, Esc/focus handling for More sheet, reduced-motion support.

## v12 — login/profile/API key audit (2026-12-20)
- Profile name/avatar editable in Settings + Profile; sync login optional in Settings (not login-first).
- API keys: masked drawer showing last-4 only, add/delete/select active key, auto failover on quota/invalid key; saved keys are never pre-filled into inputs.
- No Gemini key embedded.

## v13 font reduction (2026-12-20)
Slightly smaller text across chat (14px), chat list (13px) and settings (13.5px); 44px tap targets and 16px form inputs (no iOS zoom) unchanged.

## v14 professional polish (2026-12-20)
One typography scale (14.5px body/chat, smaller headings/labels), «နောက်ထပ်» moved from a floating button into the header so nothing overlaps messages/composer, clean header (profile chip + title + More), consistent 12–16px card/button radii, v6/v8/v9/v10 panels restyled to theme colours instead of hard-coded navy/cyan. 44px tap targets and 16px inputs kept.


## v15 — Space-match (2026-12-20)
Layout/header/chat/composer/bottom-nav/More/Settings/profile/themes/typography aligned to Space; overlaps fixed.
