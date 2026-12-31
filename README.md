# Awesome YouTube Transcripts

A curated list of libraries, APIs, MCP servers, agent skills and apps for getting the transcript or subtitles of a YouTube video, plus speech-to-text tools for videos that have no captions.

Entries are open source unless they are in [Hosted APIs](#hosted-apis). Star counts change, so none are listed; every repo here had a commit in the last 12 months when it was added.

## Contents

- [Which tool should I use?](#which-tool-should-i-use)
- [Common questions](#common-questions)
- [Libraries](#libraries)
- [Speech-to-text for videos without captions](#speech-to-text-for-videos-without-captions)
- [Hosted APIs](#hosted-apis)
- [MCP servers](#mcp-servers)
- [Agent skills](#agent-skills)
- [Framework integrations](#framework-integrations)
- [Summarizers and apps](#summarizers-and-apps)
- [Bulk and archiving](#bulk-and-archiving)
- [Guides and references](#guides-and-references)

## Which tool should I use?

| You want to | Start with |
| --- | --- |
| Fetch captions from a script on your own machine | [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) (Python) or [YouTube.js](https://github.com/LuanRT/YouTube.js) (JavaScript) |
| Download subtitle files from the command line | [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options) with `--write-subs --write-auto-subs --skip-download` |
| Transcribe a video that has no captions | [faster-whisper](https://github.com/SYSTRAN/faster-whisper) or [whisper.cpp](https://github.com/ggml-org/whisper.cpp) on the downloaded audio |
| Fetch transcripts from a server or cloud function | A [hosted API](#hosted-apis), or a library behind your own proxies. YouTube often blocks requests from cloud IP ranges ([details](https://github.com/jdepoix/youtube-transcript-api#working-around-ip-bans-requestblocked-or-ipblocked-exception)) |
| Download every transcript from a channel or playlist | [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options) on your own machine, or a script from [Bulk and archiving](#bulk-and-archiving) |
| Do the same without code | A web tool where you paste the link, such as GetYouTubeTranscript's [channel tool](https://getyoutubetranscript.com/youtube-channel-transcripts) or [playlist tool](https://getyoutubetranscript.com/youtube-playlist-extractor) (maintains this list; 10 videos a run, 100 signed in) |
| Let an AI assistant read YouTube videos | An [MCP server](#what-is-the-best-youtube-mcp-server-for-claude-or-chatgpt) or an [agent skill](#agent-skills) |
| Read the transcript while watching, in the browser | A browser extension; [YouTube transcript Chrome extensions compared](https://getyoutubetranscript.com/best/youtube-transcript-chrome-extensions) (written by GetYouTubeTranscript) |
| Summarize a video without writing code | See [Summarizers and apps](#summarizers-and-apps), or [YouTube video summarizers compared](https://getyoutubetranscript.com/best/youtube-video-summarizers) (written by GetYouTubeTranscript) |

## Common questions

### The YouTube Data API only downloads captions for my own videos. What is the alternative?

Google's [`captions.download`](https://developers.google.com/youtube/v3/docs/captions/download) requires permission to edit the video's captions, so it does not work for other people's videos. For any public video with captions, use [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) or [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options) on your own machine, or a [hosted API](#hosted-apis) from a server. None of these needs a Google API key.

### youtube-transcript-api is blocked on my cloud server. What should I use instead?

`RequestBlocked` and `IpBlocked` are about the network the request came from, not the video. Run the same script from a home or office connection, put it [behind proxies](https://github.com/jdepoix/youtube-transcript-api#working-around-ip-bans-requestblocked-or-ipblocked-exception), or call a [hosted API](#hosted-apis), where the provider handles the blocking. [What each error means](https://github.com/tubeagentkit/youtube-transcript-errors).

### How do I fix "YouTubeTranscriptApi has no attribute get_transcript"?

youtube-transcript-api 1.2.0 removed `get_transcript()` and `list_transcripts()`. Create the object first, then call `fetch()` or `list()`. `to_raw_data()` gives the old list of dictionaries, so the rest of an older script keeps working:

```python
from youtube_transcript_api import YouTubeTranscriptApi

# before: YouTubeTranscriptApi.get_transcript(video_id, languages=["de", "en"])
transcript = YouTubeTranscriptApi().fetch(video_id, languages=["de", "en"]).to_raw_data()
```

Without `to_raw_data()` you may see `'FetchedTranscriptSnippet' object is not subscriptable`: use `snippet.text` instead of `snippet["text"]`. [The other errors old code gives](https://github.com/tubeagentkit/youtube-transcript-errors#errors-from-code-written-for-an-older-version). Tested on five versions on 30 December 2026.

### Why does youtube-transcript (npm) say "Transcript is disabled on this video" when the video has captions?

Often because YouTube blocked your server, not because of the video. In version 1.3.1 the package gives this message whenever the page has no caption list, and YouTube's "confirm you're not a bot" page has none. An HTTP 429 can also show up as `The video is no longer available` or `No transcripts are available for this video`. Open the video in a browser: if captions show there, you are blocked. [youtube-transcript-plus](https://github.com/ericmmartin/youtube-transcript-plus) 2.0.6 and later reports these blocks as `YoutubeTranscriptTooManyRequestError` instead. To get past a block, run the code from a home or office connection, send it through a proxy, or call a [hosted API](#hosted-apis). [What each message can mean](https://github.com/tubeagentkit/youtube-transcript-errors#javascript-youtube-transcript-on-npm).

### How long does YouTube take to add automatic captions to a new video or live stream?

YouTube gives no fixed time. What we measured on 29 and 30 December 2026:

- **New videos:** 72 of 74 uploads (41 channels) had captions when we looked within 6 hours of them going public, 69 of them automatic. The channel may have uploaded the video earlier than that.
- **Finished live streams:** on 9 streams we saw the automatic captions appear, first seen 1.2 to 3.8 hours after the end. Of 36 streams that had ended more than a day before, 33 had them.
- **Older videos without captions:** waiting rarely helps. Of 249 videos that were over a week old and had no captions, 1 had them when we looked again up to 15 days later.

So give a new video or a stream about a day. After that, the text has to be made from the audio: see [speech-to-text](#speech-to-text-for-videos-without-captions), or [what to do when a video has no captions](https://getyoutubetranscript.com/blog/youtube-transcript-without-captions). The channels are ones people had asked us about, and the streams are mostly from large news channels, so a small channel may see other times.

### YouTube's "Show transcript" is not working or missing. How else can I get the transcript?

Check these first. YouTube's own steps are "In the video description, click Show transcript" ([YouTube Help](https://support.google.com/youtube/answer/15930243?hl=en)):

1. **You are looking in the three-dot menu.** The button is not there. On a computer, click the description under the video to expand it, then scroll to its Transcript section.
2. **You are in a phone browser.** YouTube's mobile website has no transcript button. We opened the description of two captioned videos on m.youtube.com, signed out, on 29 December 2026, and neither had one, while youtube.com on a computer did. Use the YouTube app or a computer.
3. **The video has no captions.** The transcript is made from captions, so there is no button without them. New uploads and live streams [may get captions within hours](#how-long-does-youtube-take-to-add-automatic-captions-to-a-new-video-or-live-stream).
4. **The panel opens but stays empty.** Reload the page, then try a private window with extensions off.

If the video has captions, you can skip YouTube's panel:

- **In a browser:** paste the video link into a transcript website, such as [GetYouTubeTranscript](https://getyoutubetranscript.com) (which maintains this list), and copy the text.
- **On the command line:** use yt-dlp, as in [the SRT question](#how-do-i-download-youtube-subtitles-as-an-srt-file).

If it has none, use [speech-to-text](#speech-to-text-for-videos-without-captions) on the audio. More causes, including Shorts, live streams and members-only videos: [YouTube transcript not showing](https://getyoutubetranscript.com/youtube-transcript-not-showing).

### What is the best way to get a YouTube transcript on my phone?

- **To read along:** in the YouTube app, tap the video title to open the description, scroll to Transcript and tap Show transcript. YouTube Help describes following the text and jumping to a line, not copying it.
- **To copy the text (iPhone or Android):** in the YouTube app, tap Share, then Copy link. Open a transcript website in Safari or Chrome, paste the link and copy the result. On [GetYouTubeTranscript](https://getyoutubetranscript.com) (which maintains this list) you can read and copy without an account, up to a daily limit; saving a file needs one.

The mobile website, m.youtube.com, shows no transcript button, so opening the video in a phone browser does not help.

### How do I get the transcript of a YouTube Short?

On a computer, the Shorts player has no "Show transcript" button. Two ways around it:

- **On YouTube:** change `/shorts/` in the address to `/watch?v=`, so `youtube.com/shorts/VIDEO_ID` becomes `youtube.com/watch?v=VIDEO_ID`. The same video opens as a normal one: expand the description and click Show transcript.
- **From the Shorts link:** paste it into a transcript website that takes Shorts links, such as the [YouTube Shorts transcript tool](https://getyoutubetranscript.com/youtube-shorts-transcript) from GetYouTubeTranscript (which maintains this list).

In code, yt-dlp takes the Shorts link as it is. youtube-transcript-api wants only the 11-character ID that follows `/shorts/`.

For every Short of a channel, give yt-dlp the channel's Shorts tab (`https://www.youtube.com/@channel/shorts`), or run [youtube-channel-transcript-downloader](https://github.com/tubeagentkit/youtube-channel-transcript-downloader) with `--tab shorts` (it needs a GetYouTubeTranscript API key).

A Short that is only music, or whose creator turned captions off, has no transcript to fetch. If someone speaks in it, use [speech-to-text](#speech-to-text-for-videos-without-captions).

### What are the alternatives to youtube-transcript-api in Python?

It depends on why you want to leave it.

**You get `IpBlocked` or `RequestBlocked`:** another free library will not fix that, because the block is on your connection. On 29 December 2026 YouTube was refusing caption requests from our home connection, and all four libraries below failed on all eight videos we tried: youtube-transcript-api with `IpBlocked`, the other three with `HTTP Error 429`. Wait, change network, use proxies, or call a hosted API:

- [getyoutubetranscript](https://github.com/tubeagentkit/youtube-transcript-api-python) - Python client for the GetYouTubeTranscript API (which maintains this list).
- [supadata](https://pypi.org/project/supadata/) - Python client for Supadata.
- Any other [hosted API](#hosted-apis), called with `requests`.

**You need something else from the library:**

| Package | Choose it when | Captions as |
| --- | --- | --- |
| [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) | You only need the text and its timings | Python objects, plus JSON, SRT, VTT and plain text formatters |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | You also want the video, audio or metadata, or whole channels | Files (VTT, SRT, JSON3), or caption links from `extract_info()` |
| [pytubefix](https://github.com/JuanBindez/pytubefix) | You already download videos with it | SRT or plain text from `yt.captions` |
| [pytube](https://github.com/pytube/pytube) | You have older pytube code. It is being updated again: 17.1.0 came out on 27 December 2026 | SRT, VTT, JSON or plain text from `yt.captions` |

**The video has no captions:** none of these can help. Use [speech-to-text](#speech-to-text-for-videos-without-captions).

### What are the alternatives to Apify's YouTube transcript scrapers?

**First check the scraper itself.** Each one on Apify is an "Actor", maintained by the developer who published it. If yours stopped working, look for the [Under maintenance label](https://docs.apify.com/actors/store) and read its Issues tab. Another transcript Actor may fix it without leaving Apify, but compare what each one charges for: a result, a start, or both.

**Move to a transcript API when your code asks for one video and waits for the answer.** Apify can do that too, but its waiting call starts an Actor run each time and [answers 408 if the run takes over 300 seconds](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post). With a transcript API it is one request:

```sh
curl "https://getyoutubetranscript.com/api/v1/transcript?v=VIDEO_ID" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

| You need | Look at |
| --- | --- |
| YouTube transcripts, plus search, channels and playlists | [GetYouTubeTranscript](https://getyoutubetranscript.com/youtube-transcript-api) (maintains this list) or [TranscriptAPI](https://transcriptapi.com/docs/api/) |
| One endpoint for YouTube, TikTok, Instagram, X and Facebook | [Supadata](https://docs.supadata.ai/get-transcript) |
| Transcripts next to other social media data | [ScrapeCreators](https://docs.scrapecreators.com/v1/youtube/video/transcript/) |
| Speech-to-text for your own files as well | [YouTubeTranscript.dev](https://www.youtubetranscript.dev/api-docs) |
| Something free on your own computer | [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) or [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options) |

**Stay with Apify** if you also scrape other websites there, or rely on its [schedules](https://docs.apify.com/actors/running/schedules) and stored datasets.

Read from each service's own documentation on 29 December 2026; apart from our own API, we did not test them for this answer.

### What are the alternatives to Supadata?

It depends on what you use Supadata for:

| You use it for | Look at |
| --- | --- |
| YouTube transcripts, including videos without captions | [GetYouTubeTranscript](https://getyoutubetranscript.com/youtube-transcript-api) (maintains this list; also search, channels, playlists and comments) or [YouTubeTranscript.dev](https://www.youtubetranscript.dev/api-docs) |
| YouTube videos that have captions | [TranscriptAPI](https://transcriptapi.com/docs/api/) |
| TikTok, Instagram, X and Facebook as well | [ScrapeCreators](https://docs.scrapecreators.com/v1/youtube/video/transcript/) |
| YouTube captions for free, on your own computer | [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) |
| Turning web pages into text | [Firecrawl](https://www.firecrawl.dev/) |

**Stay with Supadata** if you want video transcripts from all those platforms and web pages with one key.

Taken from each service's own site, last read between 13 and 31 December 2026; apart from our own API, we did not test them for this answer. With prices: [Supadata alternatives compared](https://getyoutubetranscript.com/best/supadata-alternatives) (written by GetYouTubeTranscript).

### How do I download YouTube subtitles as an SRT file?

With [yt-dlp](https://github.com/yt-dlp/yt-dlp) and ffmpeg installed:

```sh
yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "en-orig,en" -i --convert-subs srt "VIDEO_URL"
```

This saves the English subtitles, written or automatic, without the video. `en-orig` is the original automatic track, and `-i` keeps going when the other one is refused. For another language, replace `en` in both places. Errors 403 and 429 are covered in [the next question](#how-do-i-get-youtube-subtitles-with-yt-dlp-without-error-403-or-429).

### What are the alternatives to DownSub for downloading subtitles?

First check why you are leaving it.

**It finds no subtitles for your video:** [DownSub's own answer](https://downsub.com/sites/youtube) is that the video has no subtitle track, or the words are part of the picture. Another caption downloader will not find any either. Use [speech-to-text](#speech-to-text-for-videos-without-captions).

**You want the same free download somewhere else:**

| Tool | Choose it when | Saves | Account |
| --- | --- | --- | --- |
| [SaveSubs](https://savesubs.com/sites) | You want the closest match: paste a link from YouTube, Viki, Vimeo, Dailymotion, Facebook or KOCOWA | SRT, VTT, text | No |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp#subtitle-options) | You are fine with a command line, or need many videos at once | SRT, VTT, ASS, LRC | No |
| [Ripify](https://ripify.co/transcribe/youtube-transcript) | You only need YouTube, in any caption language the video has | SRT, VTT, text | No |
| [GetYouTubeTranscript](https://getyoutubetranscript.com/download-youtube-subtitles) (maintains this list) | You only need YouTube, and also want CSV, JSON or Markdown, or an API | SRT, VTT, text, CSV, JSON, Markdown | To save a file, not to read or copy |

**You need a whole playlist:** on DownSub that is part of the paid plan. yt-dlp does it for free, see [every video in a channel or playlist](#how-do-i-get-the-transcripts-of-every-video-in-a-youtube-channel-or-playlist).

**You download from WeTV, Viu or iQIYI:** stay with DownSub. It lists all three, and the three websites in the table do not.

Taken from each tool's own pages on 29 December 2026; we did not test the downloads. Longer version with prices: [DownSub alternatives compared](https://getyoutubetranscript.com/best/downsub-alternatives) (written by GetYouTubeTranscript).

### How do I get YouTube subtitles with yt-dlp without error 403 or 429?

**`HTTP Error 429: Too Many Requests` on subtitles** is usually about the track, not the number of requests. A [yt-dlp maintainer explains](https://github.com/yt-dlp/yt-dlp/issues/13831#issuecomment-3712613129) that only automatically translated captions are affected, and plain `en` can be one of those even on an English video. Ask for the original track with `--sub-langs en-orig`. When you don't know the language, `yt-dlp --print language "VIDEO_URL"` shows the video's label. The label can be wrong: if yt-dlp then finds no subtitles, run `--list-subs` and use the `-orig` track it shows. Avoid `--sub-langs ".*-orig"`: YouTube makes captions for every automatic dub and yt-dlp names those `-orig` too, so a dubbed video returns several languages (an English video we checked on 31 December 2026 had 19). On three videos with automatic captions (yt-dlp 2026.10.26, home connection, 29 December 2026), `--sub-langs en` saved 0 of 3 and `--sub-langs "en-orig,en" -i` saved 3 of 3.

**`HTTP Error 403: Forbidden`** is, in [a maintainer's words](https://github.com/yt-dlp/yt-dlp/issues/17103#issuecomment-4920973194), expected with an outdated yt-dlp, misused extractor arguments, a data center IP address, IPv6 (try `--force-ipv4`), a VPN or proxy, or mass downloads. So:

1. Update with `yt-dlp -U`, or switch to the nightly build with `yt-dlp --update-to nightly`.
2. Add `--skip-download` if you only need the text, so no video file is requested.
3. Run it from a home connection, and add `-t sleep` for long lists.
4. If video downloads still fail, read yt-dlp's [PO Token Guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide).

If it has to run on a server, a [hosted API](#hosted-apis) makes the requests from its own network instead of yours.

### How do I get the transcripts of every video in a YouTube channel or playlist?

- **Free, on your own computer:** give [yt-dlp](https://github.com/yt-dlp/yt-dlp) the channel or playlist link instead of a video link. It saves one subtitle file per video:

  ```sh
  yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "en-orig,en" -i --convert-subs srt "https://www.youtube.com/@CHANNEL/videos"
  ```

- **From a server or on a schedule:** a script that uses a hosted API, such as [youtube-channel-transcript-downloader](https://github.com/tubeagentkit/youtube-channel-transcript-downloader) (written by GetYouTubeTranscript, needs an API key), which writes one text file per video and skips the ones you already have.
- **Without code:** paste the channel link into the [channel transcript tool](https://getyoutubetranscript.com/youtube-channel-transcripts), or a playlist link into the [playlist tool](https://getyoutubetranscript.com/youtube-playlist-extractor) (both by GetYouTubeTranscript, which maintains this list). Pick the videos and download one .txt file with every transcript: 10 videos a run without an account, up to a daily limit, or 100 signed in, which uses credits. For more than 100 videos, run it again or use one of the two ways above.

Expect some gaps: of 15,862 different videos GetYouTubeTranscript fetched live from 15 to 28 December 2026, about 15% had no captions.

### How do I bulk extract YouTube transcripts for an entire channel via API?

Google's own API can't do it for other people's channels, so use a [hosted API](#hosted-apis) that lists a channel's videos and returns their transcripts. With GetYouTubeTranscript (which maintains this list) it takes three calls:

```sh
# 1. List the channel's videos, newest first, one page at a time
curl "https://getyoutubetranscript.com/api/v1/channel/videos?channel=@CHANNEL" -H "Authorization: Bearer $GYT_API_KEY"

# 2. Queue up to 100 of the video ids in one batch
curl -X POST "https://getyoutubetranscript.com/api/v1/batch" -H "Authorization: Bearer $GYT_API_KEY" \
  -H "Content-Type: application/json" -d '{"videos": ["VIDEO_ID_1", "VIDEO_ID_2"]}'

# 3. Read the transcripts with the batch_id from step 2
curl "https://getyoutubetranscript.com/api/v1/batch?id=BATCH_ID" -H "Authorization: Bearer $GYT_API_KEY"
```

For the next page of videos, call step 1 with `?continuation=TOKEN` instead of `?channel=`, using the `continuation_token` from the last reply. Step 1 lists normal videos; add `&tab=shorts` for Shorts. If step 3 returns a `next_offset`, add `&offset=` with that number to read the rest. To be told when a batch is done, pass a `webhook_url` in step 2. The [API docs](https://getyoutubetranscript.com/docs) list every field and the cost of each call. If you'd rather not write code, [this script](https://github.com/tubeagentkit/youtube-channel-transcript-downloader) does the whole channel for you.

### How do I get a YouTube transcript translated into another language?

First check whether the video already has captions in your language, because a track the creator added beats any machine translation. `yt-dlp --list-subs "VIDEO_URL"` lists them under "Available subtitles". If there is none:

- **Only to read along while watching:** in the YouTube app, tap Settings > Captions > Auto-translate and pick a language ([YouTube Help](https://support.google.com/youtube/answer/100078?co=GENIE.Platform%3DAndroid&hl=en)). This changes the subtitles on the video and gives you no text to copy.
- **As text, free:** get the transcript in its original language, then paste it into ChatGPT, Claude or another translator.
- **As text, from code or an AI assistant:** a hosted API that translates for you. With GetYouTubeTranscript (which maintains this list), add `translate=es` to a [transcript request](https://getyoutubetranscript.com/docs) and the timestamps stay in place. Its Chrome extension and MCP server can translate too: [the three ways](https://getyoutubetranscript.com/translate-youtube-transcript).

**Why the usual commands fail:** `youtube_transcript_api VIDEO_ID --translate es` and `yt-dlp --write-auto-subs --sub-langs es` ask YouTube for its machine-translated track, which YouTube often refuses. We tested this on 29 December 2026 from a home connection with youtube-transcript-api 1.2.6. The original captions came back 9 times out of 9 on eight videos, and the translated ones 0 times out of 8, reported as "YouTube is blocking requests from your IP" (`IpBlocked`). yt-dlp got `HTTP Error 429` for the translated track. To tell this apart from a real IP block, ask for the original language: if that works, only the translation is being refused. [IpBlocked explained](https://github.com/tubeagentkit/youtube-transcript-errors/blob/main/errors/ipblocked.md) has the code to handle it and the library maintainer's own explanation.

### Can Claude watch YouTube videos?

No, not from a link. Claude opens the page of a YouTube link, but it can't play the video or hear it, and [the files it accepts](https://support.claude.com/en/articles/8241126-uploading-files-to-claude) are documents and images, not video. What works is giving Claude the transcript:

- **One video, no setup:** copy the transcript, from YouTube's own "Show transcript" or a transcript website, and paste it into the chat.
- **Every video you mention:** add an [MCP server](#what-is-the-best-youtube-mcp-server-for-claude-or-chatgpt) in Claude's connector settings. Claude then fetches transcripts itself.
- **In Claude Code:** an MCP server, or an [agent skill](#agent-skills).

Claude then knows what is said in the video, not what is only shown on screen. For that, add screenshots. Steps for each way, with a test: [Can Claude watch YouTube videos?](https://getyoutubetranscript.com/blog/youtube-transcript-for-claude) (written by GetYouTubeTranscript).

### What is the best YouTube MCP server for Claude or ChatGPT?

It depends on what you need from YouTube. ChatGPT connects to a server by its web address, so for ChatGPT pick a hosted one. Claude Desktop, Claude Code and Cursor also run local ones.

| MCP server | Pick it when | Runs | Account |
| --- | --- | --- | --- |
| [GetYouTubeTranscript](https://github.com/tubeagentkit/youtube-mcp) (maintains this list) | You want transcripts plus YouTube search, channels, playlists and comments, and a transcript made from the audio when a video has no captions | Hosted | Yes |
| [TubeAlfred](https://github.com/tubealfred/youtube-mcp) | You also want trending videos and hashtag search | Hosted | Yes |
| [BulkTranscripts](https://github.com/pratie/bulktranscripts-mcp) | You want up to 1,000 videos of a channel or playlist in one job | Hosted | Yes |
| [Promethic Labs YouTube MCP](https://github.com/Promethic-Labs/youtube-mcp) | You want search and comments from a local server and have your own YouTube API key; transcripts work without one | On your computer | No |
| [jkawamoto/mcp-youtube-transcript](https://github.com/jkawamoto/mcp-youtube-transcript) | You only need transcripts and want them free and local | On your computer | No |

Taken from each project's own page on 31 December 2026; we did not test the other servers. The hosted ones have a free allowance and then cost money: see each project's pricing page. More servers, with setup steps: [YouTube MCP servers compared](https://getyoutubetranscript.com/best/youtube-mcp-servers) (written by GetYouTubeTranscript).

### How do I give Claude Code or Cursor access to YouTube videos?

Add an MCP server that returns transcripts. Two ways, both from the [MCP servers](#mcp-servers) list:

- **Local, no account:** [jkawamoto/mcp-youtube-transcript](https://github.com/jkawamoto/mcp-youtube-transcript) runs on your computer and needs [uv](https://docs.astral.sh/uv):

  ```sh
  claude mcp add youtube-transcript -- uvx --from git+https://github.com/jkawamoto/mcp-youtube-transcript mcp-youtube-transcript
  ```

- **Hosted, nothing to install:** [tubeagentkit/youtube-mcp](https://github.com/tubeagentkit/youtube-mcp) (by GetYouTubeTranscript, needs an account) also searches YouTube and lists channels and playlists. Run this, then type `/mcp` in Claude Code to sign in:

  ```sh
  claude mcp add --transport http youtube-transcript https://getyoutubetranscript.com/api/mcp
  ```

In Cursor, add the same command or address in the MCP settings. The agent reads what is said in the video, not what is only shown on screen.

### How do I get YouTube transcripts in Zapier, n8n or Make?

- **All three:** call a [hosted API](#hosted-apis) with a Webhooks by Zapier GET step, the HTTP Request node in n8n or the HTTP module in Make. Zapier includes Webhooks in its [paid plans only](https://help.zapier.com/hc/en-us/articles/8496326446989-Send-webhooks-in-Zaps). For example, with GetYouTubeTranscript: `GET https://getyoutubetranscript.com/api/v1/transcript?url=VIDEO_URL` and the header `Authorization: Bearer YOUR_API_KEY`.
- **Zapier, with an app:** the [GetYouTubeTranscript app](https://getyoutubetranscript.com/integrations/zapier) adds a transcript step to a Zap (by invite link, needs an API key).
- **Self-hosted n8n:** install a community node from npm, such as [n8n-nodes-getyoutubetranscript](https://github.com/tubeagentkit/n8n-nodes-getyoutubetranscript) (by GetYouTubeTranscript). n8n Cloud only allows [verified community nodes](https://docs.n8n.io/integrations/community-nodes/installation/), so use the HTTP Request node there.

A script that scrapes YouTube directly often fails in these tools, because they run in the cloud and YouTube blocks many cloud IP addresses.

### Which transcript tools say why a video failed (private, age-restricted, no captions)?

Checked in each project's source or docs on 2026-12-29:

| Tool | How it reports the cause |
| --- | --- |
| [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api/blob/master/youtube_transcript_api/_errors.py) | Python exception classes, such as `TranscriptsDisabled`, `NoTranscriptFound`, `AgeRestricted`, `VideoUnavailable` and `VideoUnplayable` |
| [TranscriptAPI](https://transcriptapi.com/docs/api/) | A `code` on every 404: `no_captions`, `video_unavailable` (deleted, private or members-only), `age_restricted`, `live_not_started`, `no_transcript_for_requested_languages` |
| [Supadata](https://docs.supadata.ai) | HTTP 206 with `transcript-unavailable`, and HTTP 403 for private or restricted content |
| [GetYouTubeTranscript](https://getyoutubetranscript.com/openapi.json) | `VIDEO_UNAVAILABLE` with a `reason` of `private`, `age_restricted`, `members_only` or `removed`; `TRANSCRIPT_DISABLED` for no captions, with a `reason` of `live_now` or `upcoming` for a stream that has not ended (added 2026-12-30); a separate code for a missing language |

We found no separate code for region-blocked videos in any of the four.

## Libraries

### Python

- [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api) - Fetches manual and auto-generated transcripts, lists available languages and translates them. No API key or headless browser. Includes a CLI.
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - The standard video downloader. Its [subtitle options](https://github.com/yt-dlp/yt-dlp#subtitle-options) save captions as VTT, SRT or JSON3 without downloading the video.

### JavaScript and TypeScript

- [YouTube.js](https://github.com/LuanRT/YouTube.js) - Client for YouTube's internal InnerTube API. `getTranscript()` returns timed segments ([example](https://github.com/LuanRT/YouTube.js/tree/main/examples/transcript)).
- [youtube-transcript](https://github.com/Kakulukian/youtube-transcript) - Small npm package with a single `fetchTranscript()` call. Uses an unofficial endpoint, so it can break when YouTube changes.
- [youtube-transcript-plus](https://github.com/ericmmartin/youtube-transcript-plus) - TypeScript package that lists available languages, exports SRT and WebVTT, caches results and takes your own `fetch` for proxies. Since 2.0.6 it reports a block by YouTube as a block, not as missing captions.

## Speech-to-text for videos without captions

- [Whisper](https://github.com/openai/whisper) - OpenAI's open speech recognition model, the base most tools below build on.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Whisper reimplemented on CTranslate2. Several times faster than the original with lower memory use.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper in C/C++. Runs on CPU, Apple Silicon and small devices.
- [WhisperX](https://github.com/m-bain/whisperX) - Adds word-level timestamps and speaker diarization to Whisper.
- [insanely-fast-whisper](https://github.com/Vaibhavs10/insanely-fast-whisper) - CLI for batched Whisper transcription on GPUs.

## Hosted APIs

Use these when you need transcripts from servers that YouTube blocks, or don't want to run proxies. All are commercial services; check each site for current pricing and limits.

- [CodePulse YouTube Transcript API](https://apify.com/codepulsehq/youtube-transcript-api) - Apify Actor with a REST API and MCP tool for transcripts of videos, playlists and channels. Output as text, timestamps, chunks for RAG, Markdown, SRT and VTT.
- [GetYouTubeTranscript](https://getyoutubetranscript.com) - REST API and remote MCP server for transcripts, YouTube search, channels and playlists. Python and Node SDKs.
- [SearchAPI](https://www.searchapi.io/docs/youtube-transcripts) - YouTube transcripts endpoint inside a general search API.
- [Supadata](https://supadata.ai) - Transcripts and metadata for YouTube, TikTok, Instagram, X, Facebook and web pages.
- [TranscriptAPI](https://transcriptapi.com) - YouTube transcripts, search, channels and playlists, with an MCP server.
- [TranscriptOut](https://transcriptout.com) - YouTube transcript API with agent skills and an MCP server.
- [YouTube Transcript (youtube-transcript.io)](https://www.youtube-transcript.io) - Web tool and API for YouTube transcripts.
- [YouTube Transcript AI (Apify)](https://apify.com/plainprobe/youtube-transcript-ai) - Transcripts of YouTube videos, playlists or channels as text, timestamped segments and RAG-ready chunks, through the Apify API.

## MCP servers

[Model Context Protocol](https://modelcontextprotocol.io) servers let Claude, Cursor, VS Code and other MCP clients read YouTube videos.

- [jkawamoto/mcp-youtube-transcript](https://github.com/jkawamoto/mcp-youtube-transcript) - Transcripts and metadata, with automatic pagination for long videos and proxy settings.
- [kimtaeyoon83/mcp-server-youtube-transcript](https://github.com/kimtaeyoon83/mcp-server-youtube-transcript) - One `get_transcript` tool, installable through Smithery.
- [anaisbetts/mcp-youtube](https://github.com/anaisbetts/mcp-youtube) - Downloads subtitles with a local yt-dlp install.
- [tubeagentkit/youtube-mcp](https://github.com/tubeagentkit/youtube-mcp) - Transcripts, search, channels and playlists through the GetYouTubeTranscript API. Remote HTTP or local stdio.
- [ZeroPointRepo/youtube-mcp](https://github.com/ZeroPointRepo/youtube-mcp) - Transcripts, search, channels and playlists through the TranscriptAPI service.

Side-by-side comparison of these and other YouTube MCP servers (hosted and local, tools, setup): [Best YouTube MCP servers compared](https://getyoutubetranscript.com/best/youtube-mcp-servers) (written by GetYouTubeTranscript).

## Agent skills

[Agent Skills](https://agentskills.io) are folders of instructions that Claude Code, Cursor, Codex and similar agents load when a task matches.

- [artemchuikin/youtube-skills](https://github.com/artemchuikin/youtube-skills) - Twelve skills for transcripts, search, channels and playlists through TranscriptOut.
- [JimmySadek/video-fetcher-to-markdown](https://github.com/JimmySadek/video-fetcher-to-markdown) - Turns YouTube, Instagram, TikTok and X video links into Obsidian-ready Markdown notes.
- [michalparkola/tapestry-skills](https://github.com/michalparkola/tapestry-skills) - Claude Code skills that download articles, PDFs and YouTube transcripts as sources.
- [tubeagentkit/youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills) - Transcripts, search, channels and playlists through the GetYouTubeTranscript API. Shell scripts, no runtime to install.
- [zarazhangrui/youtube-to-ebook](https://github.com/zarazhangrui/youtube-to-ebook) - Claude skill that turns transcripts from chosen channels into EPUB ebooks.
- [ZeroPointRepo/youtube-skills](https://github.com/ZeroPointRepo/youtube-skills) - Transcripts, search, channels and playlists through TranscriptAPI.

## Framework integrations

- [LlamaIndex YoutubeTranscriptReader](https://developers.llamaindex.ai/python/framework-api-reference/readers/youtube_transcript/) - Built-in LlamaIndex reader that loads transcripts as Documents.
- [llama-index-readers-getyoutubetranscript](https://github.com/tubeagentkit/llama-index-readers-getyoutubetranscript) - LlamaIndex reader backed by the GetYouTubeTranscript API.
- [getyoutubetranscript-haystack](https://github.com/tubeagentkit/getyoutubetranscript-haystack) - Haystack component that returns transcripts as Documents.
- [n8n-nodes-getyoutubetranscript](https://github.com/tubeagentkit/n8n-nodes-getyoutubetranscript) - n8n community node for transcripts, search, channels and playlists.
- [dify-plugin-getyoutubetranscript](https://github.com/tubeagentkit/dify-plugin-getyoutubetranscript) - Dify tool plugin for transcripts with timestamps.

## Summarizers and apps

- [martinopiaggi/summarize](https://github.com/martinopiaggi/summarize) - Summarizes videos from YouTube and 10 other sources into Markdown with any OpenAI-compatible model. CLI, Streamlit, HTTP API and Docker.
- [Milkshiift/YouTubeTLDR](https://github.com/Milkshiift/YouTubeTLDR) - Lightweight self-hosted YouTube summarizer using Gemini.
- [PaoloJN/recap](https://github.com/PaoloJN/recap) - YouTube summaries, a searchable transcript and chat about the video.
- [zarazhangrui/youtube-digest](https://github.com/zarazhangrui/youtube-digest) - Turns videos into study material with transcripts, bilingual translation and notes.
- [DevRico003/youtube_summarizer](https://github.com/DevRico003/youtube_summarizer) - Next.js app for AI summaries of YouTube videos.
- [jimmc414/onefilellm](https://github.com/jimmc414/onefilellm) - Combines GitHub repos, papers, web pages and YouTube transcripts into one text file for an LLM prompt.
- [tubeagentkit/youtube-transcript-userscript](https://github.com/tubeagentkit/youtube-transcript-userscript) - Userscript for Tampermonkey or Violentmonkey that adds a Transcript button to YouTube videos and Shorts, opening the timestamped transcript on GetYouTubeTranscript in a new tab.
- [TranscriptWorks](https://transcriptworks.com/youtube-transcript) - Free YouTube transcript generator with no sign-up. Paste a link and download the transcript as text, SRT or VTT.

## Bulk and archiving

- [HuberNicolas/youtube-transcript-downloader](https://github.com/HuberNicolas/youtube-transcript-downloader) - Downloads the transcripts of videos and playlists as text, JSON, SRT or WebVTT files.
- [tubeagentkit/youtube-channel-transcript-downloader](https://github.com/tubeagentkit/youtube-channel-transcript-downloader) - One Python file that saves every transcript from a channel or playlist, one file per video plus an index, through the GetYouTubeTranscript API. Reruns fetch only new videos. Also on PyPI: `pip install youtube-channel-transcripts`.
- [openzim/youtube](https://github.com/openzim/youtube) - Packs a channel or playlist, with its subtitles, into an offline ZIM archive for Kiwix.
- [Ebrizzzz/Youtube-playlist-to-formatted-text](https://github.com/Ebrizzzz/Youtube-playlist-to-formatted-text) - Desktop app that pulls a playlist's transcripts and turns them into a formatted book with Gemini.
- [Dicklesworthstone/bulk_transcribe_youtube_videos_from_playlist](https://github.com/Dicklesworthstone/bulk_transcribe_youtube_videos_from_playlist) - Transcribes a whole playlist with Whisper.

## Guides and references

- [Working around IP bans](https://github.com/jdepoix/youtube-transcript-api#working-around-ip-bans-requestblocked-or-ipblocked-exception) - Why transcript requests from cloud servers get `RequestBlocked` or `IpBlocked`, and how proxies help.
- [yt-dlp subtitle options](https://github.com/yt-dlp/yt-dlp#subtitle-options) - Every flag for choosing subtitle languages and formats.
- [youtube-transcript-errors](https://github.com/tubeagentkit/youtube-transcript-errors) - What each error from youtube-transcript-api (Python), youtube-transcript (npm) and yt-dlp means, what triggers it and what to do about it.
- [youtube-transcript-benchmark](https://github.com/tubeagentkit/youtube-transcript-benchmark) - Open, reproducible comparison of transcript methods by success rate and latency.
- [YouTube transcript API options compared](https://getyoutubetranscript.com/blog/best-youtube-transcript-apis) - The youtube-transcript-api library, yt-dlp, Apify, TranscriptAPI, Supadata and GetYouTubeTranscript side by side on price, platforms and where each one breaks in production (written by GetYouTubeTranscript).

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

This list is maintained by the team behind GetYouTubeTranscript, so some entries are our own projects. Competing tools are listed on the same terms, and a PR that improves a description of ours is as welcome as any other.

## License

[CC0 1.0](LICENSE). To the extent possible under law, the contributors have waived all copyright to this list.
