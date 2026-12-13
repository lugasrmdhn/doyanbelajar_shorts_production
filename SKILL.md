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

- Dub every video with Google Gemini TTS (order of lugas 12 Dec 2026): model gemini-2.5-flash-preview-tts via generativelanguage.googleapis.com :generateContent with responseModalities AUDIO, credentials through connector custom.google-gemini-doyanbelajar-2, following the pattern of ~/workspace/doyanbelajar/kurma-video/gemini_tts.py, with NO temperature parameter. Voices: Achird for DoyanBelajar, Puck for Paloetive, Fenrir for BlockTruth. For DoyanBelajar, prepend the style text in ~/workspace/doyanbelajar/gemini-sample/style.txt verbatim before the narration text. Never use the gemini-3.8-flash-tts model for dubbing: it reads the style prompt aloud (tested 12 Dec 2026).

- Dub at one uniform speed near 150 words per minute across the whole script, with the tempo coming from the Gemini narration itself (script word count and punctuation), keep pauses natural at commas and periods, and use no atempo or time stretch anywhere in the chain.

- Do not use Considerate Bell, ElevenLabs, Helio, Ardi or any other retired voice (Considerate Bell was the standard 7-12 Dec 2026 and is retired by the 12 Dec 2026 order), and re-dub an older voice build before it airs.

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

- Verify the finished published artifact against its production checklist before you report it done, and confirm the voice is the channel's Gemini voice (Achird for DoyanBelajar, Puck for Paloetive, Fenrir for BlockTruth).

## Available connectors

- Use muse.connector_search to find other connectors and muse.skill_search to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with the Custom Connectors and MCPs skill, or build a custom connector.

## Alternatives for better results

- Rebuild only the broken scene when a correction names one scene and keep the verified scenes unchanged.
