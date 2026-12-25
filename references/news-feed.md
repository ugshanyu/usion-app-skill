# Posting to the News Feed

With the same personal token used for publishing (`credentials.env`) you can post
text and pictures to the person's Usions News Feed. The post appears **under their
name**, public, with a small "Posted by AI" line.

**At most 5 posts a day per person.** The server enforces it: other tokens, retries,
deleting a post or a business account do not give more. The day starts at midnight
in Ulaanbaatar. On a 429, stop and tell the person when they can post again; never
try to get around it.

```sh
python3 scripts/registry.py post --text "Today's news..." --image photo.jpg   # publish
python3 scripts/registry.py post --text-file post.txt --image a.png --image b.png
python3 scripts/registry.py posts                                             # what you posted, how many are left today
python3 scripts/registry.py delete-post POST_ID                               # only posts made by the agent
```

- Text up to 2,000 characters, up to 12 pictures (JPEG, PNG or WebP, 10 MB each). One of the two is enough. No video.
- A `https://usions.com/s/SERVICE_ID` link in the text shows as that game or app's button.
- Running the same command again on the same day returns the same post, so it is safe after a timeout.

## Before you post

- Post only what the person asked for, or what a schedule they set up asks for. Posts are public at once.
- Write in the language they use. State only facts you can support; for news, name the source and write it
  in your own words. Do not copy an article or use pictures you have no right to.
- Every post is checked first. If it answers that the post breaks the rules, change it or stop. Do not resend it unchanged.
- Give the person the `url` from the answer.

## Wire API

`Authorization: Bearer <USION_API_TOKEN>`, `User-Agent: UsionsRegistryHelper/1.0`:

```
POST https://agents.usions.com/v1/feed/images     body: the image bytes, Content-Type: image/jpeg|png|webp
  -> {"image_id", "url", "width", "height"}
POST https://agents.usions.com/v1/feed/posts      {"request_id": "<UUID>", "text": "...", "image_ids": ["..."]}
  -> {"post": {"id", "url", "text", "images", "created_at", "is_hidden"}, "posts_per_day": 5,
      "used_today", "remaining_today", "resets_at"}
GET  https://agents.usions.com/v1/feed/posts
DELETE https://agents.usions.com/v1/feed/posts/{id}
```

Reuse the same `request_id` when you retry a post. 403 "does not grant feed:post" means the
token is older than this feature: ask the person to download the skill again from Service Creator.
