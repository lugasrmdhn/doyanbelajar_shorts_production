# Doyanbelajar Shorts Production

## Choose a fresh concept and keep the slot safe

- Read the concepts bank before you offer a concept and do not repeat a concept already offered, rejected, made or benched.

- Send the concept to the user first when time allows and post an approved concept immediately.

- Auto-pick the next fresh concept when the user does not reply, and never leave a slot empty waiting for a choice.

- Treat the production rules as fixed and change a rule only when the user asks and then confirms he wants it.

## Build from a storyboard and dub in the locked voice

- Start every automation video from a storyboard table saved as storyboard.md in the video folder with time, narration, footage, keywords, link and licence for each sentence.

- Search for real moving footage first for every sentence and use footage that matches the sentence literally at that second, at 1080p or higher with no large watermark, and reject CC BY-SA material.

- Keep one clip per sentence, do not repeat a clip inside one video, and do not reuse a clip from an earlier video.

- Ban still photos in automation video and use a photo only when the footage truly does not exist after a genuine search, when it shows the exact subject, kept brief, and with the reason and search keywords recorded in storyboard.md, and rewrite a sentence to match footage that exists when neither exists.

- Put no word by word subtitles and no keyword headline in the middle of narration, and put no chapter cards in a long form video.

- Write the narration in everyday conversational Indonesian that is warm and friendly like people talking, keep the facts accurate, and apply this language rule to YouTube only.

- Dub DoyanBelajar with Google Gemini TTS (order of lugas 12 Dec 2026): model gemini-2.5-flash-preview-tts via generativelanguage.googleapis.com :generateContent with responseModalities AUDIO, following the pattern of ~/workspace/doyanbelajar/kurma-video/gemini_tts.py, with NO temperature parameter. Voice: **Achird for DoyanBelajar**. (Channel scope note: BlockTruth uses Gemini Fenrir; Paloetive left Gemini on 13 Dec 2026 and uses Considerate Bell — Puck is dormant, do not use it for Paloetive.) Prepend the style text in ~/workspace/doyanbelajar/gemini-sample/style.txt verbatim before the narration text. Never use the gemini-3.8-flash-tts model for dubbing: it reads the style prompt aloud (tested 12 Dec 2026).
- Draw keys from the full pool of 15 Gemini connectors in three families (custom.google-gemini-{doyanbelajar,blocktruth,paloetive}-1..-5) with quota separate per family; prove the pool by probing the connectors, never by listing folders. On HTTP 429 rotate key, then family, with brief pauses (quota recovers in short windows); report the queue blocked only when all 15 keys are exhausted.
- Screen every take for tone before stitching (lugas correction 13 Dec 2026): compare each take against the approved reference samples in ~/workspace/doyanbelajar/voice-samples-13des/ — reject and re-dub any take whose speaking rate drifts more than ±8% or whose median F0 drifts more than ±15% from the reference, even when its words and tempo pass. Voice samples sent to lugas are always mp4 video, never audio only. Already-aired videos are not re-dubbed; the filter applies to unaired/scheduled packages.

- Dub at one uniform speed near 150 words per minute across the whole script, with the tempo coming from the Gemini narration itself (script word count and punctuation), keep pauses natural at commas and periods, and use no atempo or time stretch anywhere in the chain.

- For DoyanBelajar, do not use ElevenLabs, Helio, Ardi or Considerate Bell (Considerate Bell was the standard 7–12 Dec 2026 and is retired for this channel by the 12 Dec 2026 order — it remains Paloetive's active voice, which is a different channel's rule), and re-dub an older voice build before it airs.

- Make the dubbing plan from scratch for each script and verify every fact against a live source.

- Play White Bat Audio by Karl Casey continuously at about 12 dB below the narration, and do not run any crackle treatment.

## Cut, score and check the finished video before upload

- Cut to the Kamar Film rhythm with a median shot near 5 seconds and a verbal hook over the strongest atmospheric footage in the opening seconds.

- Show the real action actually happening at the second the narration names it, including any comparator subject doing its action.

- Keep the dual watermark on every video, centre 300px at 8 percent opacity plus top left 120px at 720x1280 and about 200px at 1920x1080 at 50 percent opacity, and use no Bang Motion frames.

- Prefer 4K sources, render Shorts at 2160x3840 and long form in 4K when sources allow, and encode H.264 CRF 16 to 18 with one final encode.

- Run ~/workspace/doyanbelajar/tempo_gate.py and ~/workspace/doyanbelajar/voice_coverage_gate.py on the final file before you upload, and put both gate results in the run report.

- Treat a scene outside plus or minus 10 percent of the video median rate as not uploadable, and re-render the off-tempo passage.

- Treat the voice coverage gate as failed when the first word starts after 2.5 seconds, a gap exceeds 3.0 seconds, or the silent tail exceeds 5.0 seconds.

- Derive the duration from the narration and end the video exactly when the narration ends, with no end card or logo only frame, and never hardcode a total duration.

- Before you upload or schedule any video, transcribe the final upload file yourself with Whisper and check that the last sentence of the script is spoken whole.

- Write PARENT_VERIFY.md in the package folder with your own transcript, the last sentence and a PASS verdict, and treat a builder gate PASS log as no evidence on its own.

- Check a 1 fps contact sheet of all scenes against the storyboard, check every frame that carries text for a full fit, and re-render when any text is clipped instead of uploading.

## Thumbnail, title and publish

- Work one task at a time in this order: finish the video, verify it whole yourself, then make the thumbnail, then schedule it.

- Keep thumbnail text short at most 3 lines, open a loop with a question or the phenomenon only, and use a real photo of the subject with big DoyanTekno font text in all caps and a thick black outline, first line white and hook line yellow.

- Keep thumbnail text at least 7 percent from every edge and simulate the PC grid crop before you install any thumbnail, and re-render when any text is clipped on the PC grid instead of uploading.

- Compare the cover side by side with the channel grid before you install any thumbnail including a replacement, reject the same photo or the same moment, and include proof of the check.

- Upload a READY package as a scheduled post at its slot time as soon as it is ready, and let the slot job verify it aired.

- Put no credit in the description and no credit on screen, with no photo credit, no video credit, no data source and no narration credit line, and write the description as a summary plus hashtags plus the backsound music line only.

- Check Studio Content and the slot log before you upload, never upload a duplicate title, and never upload a video the user deleted or stopped.

- Check the previous slot Short after a new Short uploads and delete it at once when it has fewer than 20 views, and never delete a long form video under this rule.

- Verify the finished published artifact against its production checklist before you report it done, and confirm the voice is Achird.

## House adaptation — how lugas works

- The canonical rules live in `~/workspace/doyanbelajar/PRODUCTION_RULES.md` (⭐ STANDAR AKTIF block) and `~/workspace/doyanbelajar/GEMINI_TTS_RULES.md`; they win over this skill on any conflict, and production rules are PATEN — they change only on lugas's own order, after asking him whether he really wants the change.
- Storyboards follow the Chip Jensen standard in `~/workspace/paloetive/STORYBOARD_STANDARD.md` (production-contract header; 5 columns: time, narration, visual, source + licence, SFX).
- Work one task at a time: (1) video finished, (2) parent verifies the whole final file (own Whisper transcript + PARENT_VERIFY.md), (3) thumbnail, (4) schedule. A marginal gate exception (narration whole + subject gate PASS + only a measurement-artefact sub-check failing, e.g. bucket 1.38–1.45x or tempo off by ≤0.07 w/s after alternate takes are exhausted) is decided by the agent — air it and report the result; hard defects are held absolutely.
- Report briefly in casual Indonesian; note the skills used in the package BUILD_NOTE.

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Rebuild only the broken scene when a correction names one scene and keep the verified scenes unchanged.
