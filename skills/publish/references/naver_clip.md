# Naver Clip

Naver Clip posts are written by the Uplika extension in the person's own browser, the same way as Naver Blog. Call `bridge_status` before publishing.

## Options

- `options.naver_clip.categoryId`: required. Pick from `naverClip.categories` in `list_accounts` (or send `options.naver_clip.category` with the name). Ask the person; do not pick for them.
- `options.naver_clip.tags`: hashtags without `#`. Naver Clip has no tag field, so they are appended to the description; #words already in the description count too.
- `options.naver_clip.visibility`: `public` or `private`. A private clip is still posted, only the owner sees it.
- `options.naver_clip.aiGenerated`: Naver Clip's AI-use label. Media uploaded with `aiGenerated` turns it on by itself.
- `options.naver_clip.adDisclosure`: ad and sponsorship label. A legal statement; ask the person.
- `options.naver_clip.disableComments`: turn comments off for this clip.
- `options.naver_clip.draftOnly`: upload and keep it as a draft in Naver Clip Creators instead of posting.
- `options.naver_clip.contentLink`: link the clip to one post on the blog of the same Naver account, by that post's address (`https://blog.naver.com/<blogId>/<postNo>`). Other sites, other blogs and the blog's home page answer `naver_clip_link_invalid` with `reason`. If the extension cannot find that post in Naver Clip's blog list or its blog search, the clip is not posted (`clip_rejected`) and nothing is uploaded. A post published in the last few minutes can take a few minutes to show up in that search: send it again a few minutes later with the same contentLink. If the post is not in the list (deleted, or on another blog), check the address with the person. Ask the person before sending it without the link.
- `options.naver_clip.place`: tag a place on the clip, by its name exactly as Naver Map writes it. `options.naver_clip.placeAddress` (its full address exactly as Naver Map writes it, including the building or lot number and any floor, unit or building name shown) narrows it when several places share that name or the search finds many. The tag is attached only when exactly one search result matches; otherwise the clip is not posted (`clip_rejected`), nothing is uploaded, and the message says why, with the candidates it found when there are any to show: ask the person which one and send it again with that place's name and its full address as placeAddress, exactly as shown next to it. If it is not shown, use its full address exactly as Naver Map writes it. If the place is found but Naver Clip Creators does not attach it to the clip on the upload page before posting, the clip is not posted either (usually `clip_rejected`) and the uploaded video may be left as a draft in Clip Creators > Content: follow the message (for `clip_rejected` it says to leave out the place). A malformed value answers `naver_clip_place_invalid` with `reason`. If the clip went up but the tag did not attach, the result carries a warning saying what to do in Naver Clip Creators. Places in Korea only. Whether the clip shows on the place's own Naver page is up to Naver; do not promise it.

## Always ask

- Whether it is an ad or sponsored, and which category it belongs to.
- Which place to tag, if any, and whether its name is written the way Naver Map writes it.

## Not available

Read `list_platforms` and its features table. uplika posts clips, reads one back (`get_post`), lists them (`list_channel_posts`), deletes them (`delete_post`) and reads views and likes (`get_insights`). A posted clip is edited in place with `update_post` (same video id): the description is rewritten and the tags carry over, and category, visibility and the comment setting change only when you send them. The video, `draftOnly`, the cover and the content link cannot change (`naver_clip_field_not_editable`). The place changes only when you send a different one, and it cannot be taken off. Editing a clip still in drafts and comments are done in Naver Clip Creators.

- Reading, listing, deleting, editing, metrics and a place tag need a newer browser extension than posting. With an older one they answer `extension_outdated`; tell the person to update the extension in that browser.
- A clip is looked up among the profile's most recent clips. An older clip answers 409 and nothing is changed; send the person to Naver Clip Creators.
- Deleting a clip that was already deleted in Naver Clip Creators clears uplika's record.

## Pitfalls

- One video per clip. Photos and text-only posts are refused for Naver Clip.
- The person needs a Naver Clip profile; uplika does not create one. `clip_no_profile` means they make it in Naver Clip Creators and connect Naver Clip again.
- `clip_unconfirmed` means Post was pressed but the clip was not found in the list. Check Naver Clip Creators before sending again, or it may go up twice.
