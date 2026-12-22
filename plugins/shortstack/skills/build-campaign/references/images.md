# Images

Read this in step 3 when the brief or mock needs a picture: a prize photo, a logo, a hero background, or the images from a Claude Design export.

## 1. Look in the library first

Call `list_media` before uploading anything. Pass `query` with a word from the file's name if you know one. The image may already be in the media library. For an image the campaign already shows, the export gives its id as `background_image_id`; reuse that.

## 2. Uploading needs access to the person's computer

Steps 3 to 7 apply only if you can read files on the person's own computer and send them over the web yourself (for example Claude Code, a Code session in the Claude desktop app). Running code isn't enough on its own: where code runs in a sandbox (claude.ai chat with code execution, ChatGPT, Microsoft 365 Copilot), it can't see the person's files.

Otherwise the person uploads the file through ShortStack's media library. Call `open_media_library` and give its link, following "Upload it yourself with the link" below. In any Claude app, including a Code session that can't reach their files or the web, always say plainly first: "Uploading a file needs a Code session in the Claude desktop app (the Code tab). Open one there and ask again, or upload it yourself with this link." In other apps (ChatGPT, Microsoft 365 Copilot), just give the link.

## 3. Find the file on disk

The file can be:

- a path the person gives;
- an image in a Claude Design export folder (often its `images` folder);
- an image they pasted into the conversation. In Claude Code, a pasted image is saved as a file, and its path is shown with it.

A pasted image may be compressed. For a prize photo or a logo, ask whether they have the original file, unless they already said the pasted one is all they have.

If you can't find the file, ask for its path. Never search the person's whole disk.

## 4. Read its size and pixel size

Read the file's exact size in bytes, and its width and height in pixels, with whatever the computer offers for that. Read them from the file itself; never guess them from the picture.

Only PNG, JPEG and GIF files up to 10 MB can be uploaded:

- **WebP, HEIC or AVIF:** convert a copy to PNG first, into a scratch folder, never next to their file. Then read the size and pixel size of the PNG, and upload that. If the copy can't be made with what the computer has, ask the person to save the picture as PNG or JPEG. The media library page doesn't take WebP, HEIC or AVIF either, so the link is no way round it.
- **SVG or video:** say in plain words that this upload takes only PNG, JPEG and GIF pictures, and offer the link instead. The media library page takes SVG files, and video files from a ShortStack staff login.
- **Over 10 MB:** say it's too big to upload this way (the limit is 10 MB). Offer to make a smaller copy, or the link: the media library page takes bigger files from a ShortStack staff login.

## 5. Start the upload

Call `start_media_upload` with the file's name, `content_type` (`image/png`, `image/jpeg` or `image/gif`), its exact size in bytes as `file_size`, and its `width` and `height` in pixels. It returns an `id`, an `upload_url` and the `headers` to send.

If it refuses because the person isn't allowed to add files to this account, they're a team member with the view role. Don't retry, and don't offer the link: the media library page refuses them too. Tell them an owner or admin of the account can add the image, or give them a role that can add media.

## 6. Send the file within 5 minutes

The address stops working after 5 minutes. Send the file's bytes as the body of an HTTP PUT request to `upload_url`, with every header from `headers` exactly as given: `Content-Type`, `Content-Length` and any others, such as `Cache-Control`. Treat any answer other than success (a 2xx status) as a failure. Never repeat the upload address in your messages to the person: it works for this one file only.

If more than 5 minutes passed before you could send the file, don't send it: call `finish_media_upload` with that `id` to clear the unfinished upload, then call `start_media_upload` again for a new address.

## 7. Finish the upload

Call `finish_media_upload` with the `id`. It checks the file and adds it to the media library. Use the `id` it returns.

- **If it refuses because the file never arrived, or isn't the size that was promised:** start the whole upload again once: a new `start_media_upload`, the PUT, then `finish_media_upload`. If it refuses a second time, tell the person why in plain words and offer the link.
- **If it refuses because the file isn't the type you said:** don't retry. Tell the person why in plain words.
- **If the PUT fails** (the person declines the permission prompt, the network refuses it, or the address expired): still call `finish_media_upload` with the `id`, so the unfinished upload is cleared away. Then use the link instead.

## Upload it yourself with the link

When you can't upload the file yourself, the person does it through a link:

1. Call `open_media_library` and write the link it returns in your message to the person, with the sign-in note below, before you do anything else. Say which files to upload (for example "the prize photo" or "the four images in the export's images folder").
2. Tell them to sign in to the ShortStack account the campaign belongs to. Uploads through this link land in whichever account their browser is signed in to, and a campaign can only use images from its own account.
3. Wait until they say the upload is done. If they already said they'll upload the moment they get the link and asked you to go ahead, don't wait: give the link, then look once. Don't call `list_media` in a loop while you wait.
4. Call `list_media` with `newest_first: true`. Match the new files by name. If you can't tell which file is which, ask. If it isn't there yet, say so and ask the person to tell you when the upload finishes.

If the person would rather upload later, build without the image and list it under "Not done — needs you", with the media library link.

## Using a file

- An Image widget shows a file through its `background_image_id` node field (a key beside `settings`).
- A container or other widget can use one as a background: `asset(<id>)` in a style token ending `-bg-image`, usually with the matching `-bg-size` set to `cover`.
- A file marked `stock` can only be used as `background_image_id`, never in `asset(<id>)`.
- Never type an image URL. Use ids from `finish_media_upload`, `list_media` or the export.

## Alt text

Give every Image widget alt text that says what the picture shows, such as "Summit & Pine trail kit: backpack, poles and water bottle". Confirm the setting's key in `get_catalog` for the `image` type.

## Words in images

Look at each image in the screenshots. Words baked into an image can't be edited in the builder, and screen readers can't read them. If an image holds words that may change (a date, a prize, a headline), suggest live text over the image instead (see "Photo with text over it" in [recipes.md](recipes.md)). List every image with words in it under "Screenshots checked" in the report.
