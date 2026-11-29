# Sub-skill: Draft an illustration for a post

Adapted from the illustration step in github.com/sergebulaev/linkedin-skills (MIT). The original generates the image with its own paid image client. That client is not part of this plugin, and this sub-skill does not generate images or use any key: it writes the prompt, the person makes the image in the tool they already use, and the finished image goes into the post through Uplika's `media_from_url`.

Adds an optional image to a draft (feed illustration, carousel slide, or quote-card) and attaches it on publish.

## When this runs

- The person says "add an image", "make an illustration", "make a quote-card", or "add a cover" for a post.
- Offer it once after a post draft is approved, when a visual would lift reach (LinkedIn image posts get more dwell time than plain text).

## Steps

1. **Pick the kind** and say its shape:
   - `wide` / `link` (1200:628): link preview or single feed image (default for a text post)
   - `portrait` / `carousel` / `quote` (4:5): feed portrait, carousel slide, quote-card
   - `square` (1:1): generic
2. **Write the prompt.** Describe the scene concretely: subject, composition, style, palette. Default to a clean, non-literal, professional editorial look unless the Voice & Brand Profile §6 sets a `Visual style default`. Keep the post's words out of the art; image models draw text unreliably.
3. **Brand overlay.** Read `../../../references/voice-profile.md` §6 Brand assets. If a handle, brand color or logo is set, tell the person where to place it (for example the handle bottom-right in the brand color) so they add it in their image tool, where it stays crisp.
4. **Hand it over.** Show the prompt, the shape and the overlay note in one block the person can paste into their image tool.
5. **Attach.** When the person has the finished image at a public https address, call `media_from_url` with it and pass the returned id in `mediaIds` on `publish`. For an image on their device with no public address, `media_upload_link` gives them an upload page; poll `media_upload_status` until it is ready.

## Quote-cards

A quote-card is text-led. Pull the hook line (up to 280 characters), and suggest the person set it in a design tool template (Canva, Figma, Keynote) rather than an image model, so the line wraps and stays sharp. Give them the line, the handle, the shape (1:1, 4:5 or 16:9) and the brand color.

## Multi-image grid (LinkedIn, up to 10)

LinkedIn posts can carry several images in a grid (not a swipeable carousel, which the API does not support). Write one prompt per image, keep them visually consistent (same palette, same style line), and attach every finished image with `media_from_url`, then pass all the ids in `mediaIds`. LinkedIn cannot mix images with video in one post; the limits are in `list_platforms`.

## Hard rules

- Keep real words in the overlay or the design template, never baked into the prompt art.
- Never attach an image the person has not seen and approved.
