# youyou-wechat-post-clone

A Codex skill that takes an existing WeChat Official Account post and turns it into reusable assets — title, body items, topic tags, and cover image — then optionally republishes it into your own account's backend as a draft.

[中文说明](README.zh-CN.md) · [Iteration history](ITERATIONS.md)

## Use it when

- You want to clone, adapt, or re-write an existing WeChat Official Account post.
- You need the title, body text, topic tags, and images extracted into a clean copy deck.
- You want a new cover rebuilt in the same visual style as the original.
- You want the post filled into your own WeChat backend draft (文章 / 贴图) with a cover upload and ad-slot check.

## Capabilities

1. **Fetch source material** — read the public post link, extract title, item-by-item body, `#topic#` tags, and image URLs, following pagination until the document is fully read.
2. **Archive to the project folder** — download images locally, write a copy deck split into `【标题】` / `【正文】` / `【话题标签】`.
3. **Cover rebuild** — read the original cover first, record background, layout, type hierarchy, accent colour and decorative elements, then regenerate in the same style at the same aspect ratio. Style-preserving and style-differentiating variants are both supported; the instruction decides.
4. **Copy adaptation** — keep the original meaning, item structure and item count, change only the wording. Whether the title changes is decided by the user's instruction.
5. **Backend fill-in** — log in, create 文章 or 贴图, fill title/body/tags, upload the cover, verify the three ad slots, then hand the final publish click back to the user.

## Install

Clone into your skills directory, provided the target does not already exist:

```sh
git clone https://github.com/ruoruochen/youyou-wechat-post-clone.git \
  ~/.codex/skills/youyou-wechat-post-clone
```

If a local installation already exists, compare and back it up before updating. Start a new conversation to pick up the newly installed skill.

## Use

```text
$youyou-wechat-post-clone 帮我复刻这个帖子 https://mp.weixin.qq.com/s/xxxx
```

```text
$youyou-wechat-post-clone 封面重新生成，不要完全跟原文一致；正文稍加改动，标题保持不变
```

No runtime scripts, API keys, or paid services are required. Browser work depends on the host's page-control capability; the login handoff is described in `references/backend-guide.md`.

## Operating boundaries

These are part of the skill, not optional advice:

- **No comment seeding.** Do not bulk-submit comments, do not schedule self-comments to inflate the count, do not fabricate reader interaction to trigger in-comment ads. Author notes and reply scripts can be written; they are not posted on the user's behalf.
- **Publishing stays with the user.** Publish, broadcast, and submit are outward and irreversible; the user clicks the final button.
- **No credential handling.** Passwords, OTP codes, QR confirmations, and cookies are never read, entered, or relayed — authentication blockers always raise a takeover request.
- **No plagiarism assistance.** Fetch-and-adapt is for the user's own account and compliant reposts; do not help launder someone else's work or fake an original declaration.

## Ad slots are verified, not forced

The backend exposes three slots — in-article, in-comment, keyword. The skill checks each one is set to display and can save the choice as the account default. Whether an ad actually renders is decided by the platform against content and genuine interaction; it cannot be manufactured by comment volume.

## Evidence and limits

Built from a real end-to-end run on a 文章/贴图 draft: source post fetched, cover regenerated twice (differentiated, then style-preserved), body re-written with the title held fixed, draft filled and auto-saved, three ad slots verified. That run also confirmed the boundary above — the backend comment panel has no author-facing entry for posting new comments onto your own article, and arranged self-comments are not a substitute for real reader interaction.

Backend UI labels, menu names, and editor structure change without notice. `references/backend-guide.md` records the observed behaviour of one backend version and should be re-checked rather than assumed. Selector-level details are intentionally kept out of the public description.

No guarantee of reach, follower growth, or ad revenue. This skill does not replace the platform's own rules, and it is not legal advice on content rights.
