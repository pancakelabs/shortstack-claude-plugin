# Traps

Read this in step 3, before you map claims to settings. Each section is one way to get it wrong.

## V4 only

`export_campaign` refuses an older campaign with a 422 that names its version ("Campaign 123 is a V3 campaign…"). That is not a permissions problem, so don't ask for anyone's ID or login. `create_campaign` refuses a template made for the old builder. Tell the person it has to be done by hand in the legacy builder.

## Staff-only settings

The builder shows these only to ShortStack staff, and apply refuses them for everyone else. Most people using this skill are customers, so expect the dry run to refuse them with an error saying only staff can set them:

- `smart` (Smart Setup). `local` and `local_domain` are refused even for staff.
- Video: `video_mode`, `video_opacity`.
- Entry Display: `per_page_override`.
- Image Editor: `frame_multiplier`.

When a brief needs one and the dry run refuses it, don't retry it, don't bend another setting to fake it, and don't ask the person for a staff login. Leave it out, and put the claim in the report under "Not done — needs you": ShortStack support can set it. If the person is ShortStack staff, apply accepts these; set them only when the brief asks for them by name, and for `smart` copy the whole object from an existing Smart Container and set only its `version` to `"latest"`, so the new container gets the newest library version when the campaign is first published. Publishing locks each Smart Container to that version number. Never change `version` on a Smart Container the campaign already has: that swaps the library code a published campaign runs. Upgrading is done by hand with the **Upgrade** button in the Smart Container's settings.

Custom CSS (the `css` operation, or `campaign.css` in a document) is not on this list. Anyone can edit it in the style panel's CSS Editor, so apply accepts it from any login. Still set it only when the brief asks for it: it sits outside the theme, so theme changes won't reach it.

## Locked widgets

A widget is locked when its exported settings have `agent_locked: true`. Never set `agent_locked` yourself.

- For a customer, apply refuses any change to a locked widget or anything inside it, and refuses adding widgets inside one ("can only be changed by ShortStack staff"). Plan around it, and report what you couldn't change: ShortStack support can change it.
- For staff, apply accepts the change. Before changing it, or anything inside it, name it in the dry-run summary and wait for a go-ahead. That ends rule 3's exception.

## Someone else's campaign

The tools work only in the account the person connected, for staff and customers alike. A campaign from another account is refused or not found: don't retry it with other IDs.

When ShortStack staff want to help with a customer's campaign, they copy it into their own ShortStack account and tell you the copy's name or paste its builder link. Never ask for or use the customer's login.

The copy is where you and staff work out and try the changes; the customer's own campaign is never edited by staff. When the copy is done, write plain numbered steps the staff member can send the customer to make the same changes in their own builder: which widget, which setting and what value, in the order they appear in the builder.

## Feature gates

In `get_catalog`, set a key only when its `available` is `true`. `false` means the owner's plan lacks the feature. `null` means this login can't tell, so don't set it either.

Staff logins on their own account see every feature as available. That says nothing about a customer's account, so on a copy of a customer's campaign never promise the customer a feature from it.

## Weighting

When any points are set, the dry run says: "Points are set. They only change the odds if 'Give extra weight to entries with votes/points' is ticked when you pick winners."

Put that in the report's "Before you pick winners". Points are kept per round (1 to 3), and picking winners weights by one round at a time. A final vote that runs in round 2 or 3 must be picked with that round.

## Colours

Text and border colours can't be transparent (`transparent`, `rgba(...)`, `hsla(...)`, 4- or 8-digit hex, or a colour function with a `/` alpha such as `rgb(0 0 0 / 50%)`). Only tokens that `get_catalog` marks `alpha`, which are background colours, can.

## No negative sizes

Padding, width, height, radius, gap and font size can't be negative. Most size tokens have a lowest allowed value; the dry run names the token it refuses. Letter spacing may be negative. If it is refused, report it as a builder limit.

## Countdown

- Set all five: `target_year`, `target_month`, `target_day`, `target_hour`, `target_minute`.
- Ranges: year 1 to 9999, month 1 to 12, day 1 to 31, hour 0 to 23, minute 0 to 59.
- A missing part, or a 0 year, month or day, stops the whole page loading. Apply refuses it. A new Countdown starts with all five at 0, so an add must set them.
- Leave `target_zone` unset. It exists on older widgets only, and an unknown zone breaks the page.
- A date already past fires "Countdown is complete" on every page load. Apply warns; check the date is in the future.
- A day past the month's end rolls over (February 31 becomes March 3), with a warning.

## Show and hide times

`visibility.visible_at` and `visibility.hidden_at` (Start showing and Stop showing) are read as UTC unless the text carries an offset. The builder's own Visibility tab uses the campaign's time zone, so the same words can land hours apart. Always send ISO 8601 with the offset for that date (`2027-07-01T00:00:00-04:00`), and check the export's UTC time (ending in `Z`) after the real apply. The times only work while `visibility_state` is `"0"`, and only on the published page. See the End date recipe in [recipes.md](recipes.md).

## Style values

- Names: `--ct-` then lowercase letters, digits and dashes. Anything else is refused.
- A value can't contain `;`, `{`, `}`, `<`, `>`, a backslash, `url(`, `expression(`, `/*` or `*/`, and can't be over 1,000 characters. A hex escape for a non-ASCII glyph (an icon font's `\e067`) is allowed.
- A background image is `none`, one `url()` of an image in the media library, or `asset(<id>)` naming a media-library image by id. Apply turns `asset(<id>)` into that image's `url()` and refuses an id that isn't the owner's. The export gives `background_image_url` next to each widget's `background_image_id`, so you can reuse an Image widget's photo as a container background. Never type a URL.
- `null` or `""` clears a style.

## One value only

The catalog's `box_*` kinds suggest 1 to 4 values (`12px 24px`), but some tokens are used inside a `calc()` in the campaign stylesheet. More than one value there is invalid CSS, so the browser drops the rule. `get_catalog` marks them `single_value: true`, and the dry run warns. Give these one value:

- `--ct-share-widget-padding`
- `--ct-entry-carousel-nav-padding`
- `--ct-entry-carousel-pagination-dot-padding`

Border widths (`--ct-field-input-border-width`, `--ct-field-input-focus-border-width` and the other `*-border-width` tokens) take 1 to 4 values in the stylesheet, so `0 0 1px 0` draws an underline.

## Container gap carries inward

`--ct-container-gap` is the one container token that inherits into nested containers. Unless `--ct-field-multi-gap` is set, multi-part fields use it between their own parts: Name (First and Last), City/State/Zip, and Email with Confirm Email. So `--ct-container-gap: 0` on an outer layout container also makes those boxes touch. Fix it with `--ct-field-multi-gap` in `theme.types.field.widget` (every field), or set `--ct-container-gap` again on the form container's `layout` part. Date's three selects also read `--ct-field-multi-gap`, and keep `0.5em` when it's unset.

## Field and form spacing

- Field widgets and rich text have widget padding (15px by default); the submit block has `--ct-form-submit-block-padding`, `0 15px` by default, so the button lines up with them. If you change `--ct-widget-padding` on fields, set the submit block padding to the same left and right values.
- A container with `--ct-container-grid-template-columns` stacks to one column on phones, and its gap becomes the space between rows. Fields add their own bottom margin on top. For a row of fields, set `--ct-container-mobile-gap` (for example `0`) on that container's `layout` part.

## Boolean and checkbox text

A Boolean field's text is styled by the `checkbox` part's `--ct-field-radio-*` tokens, letter spacing included (`--ct-field-radio-letter-spacing`). Only the asterisk and margin come from `label`. The weight defaults to emphasis (bold); set `--ct-field-radio-font-weight` for a lighter opt-in line.

Fancy checkbox icons replace the browser's own box. Turn them on for every field in the theme, not per widget: `theme.types.field.checkbox` with `--ct-field-fancy-icon-display: inline-block` and `--ct-field-fancy-native-display: none` (set both together). Do the same in the `radio` part for choice lists. Use this on any dark or custom theme, where the native box clashes.

## Not available

There is no tool to publish. A widget's `name` (its CSS ID) is automatic and can't change (its `title` can); use a `ref` to point at a new widget within one change. Find the campaign with `list_campaigns` or a pasted builder link rather than asking for its ID. You can upload an image file only where you can read files on the person's own computer and send them over the web yourself (for example Claude Code; not claude.ai chat, even with code execution, ChatGPT or Microsoft 365 Copilot); elsewhere the person uploads it through the `open_media_library` link. See [images.md](images.md). Never type an image URL. Report the rest.

## Limits

30 screenshots per 10 minutes; about 300 tool calls an hour. See [screenshots.md](screenshots.md).

## Replace mode deletes

`mode: "replace"` deletes every widget the document leaves out, and clears device restrictions it doesn't mention. Use `patch` for edits. See [format-v2.md](format-v2.md).

## Typos

Builder-managed keys (`settable: false`) are dropped, with a warning, from widgets added by any document. An unknown key is refused with a 422 in an update, in `operations`, and in a document whose `campaign` block has no `id`, `digest` or `environment`. The one exception: in widgets added by a document that has one of those (an export counts), an unknown key is dropped with a warning instead. So a typo can vanish quietly. Read every warning in the dry run.
