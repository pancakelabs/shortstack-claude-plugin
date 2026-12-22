# Recipes

Use this in step 2 of the workflow. Each recipe is a starting widget tree for one kind of campaign. Change it to fit the brief; don't copy it blindly. `get_catalog` is the source of truth for types and settings. This file does not list settings: for what a claim sets, see [claims-to-settings.md](claims-to-settings.md); for how a document is shaped, [format-v2.md](format-v2.md); for what goes wrong, [traps.md](traps.md).

How to read a tree: `label type — key settings`. A widget indented under another is its child. The labels (`card`, `name_field` and so on) are refs, not names: a new widget's name is automatic, as in the builder. Give each new widget its label as `ref`, use the label wherever the tree points at that widget (such as `share_widget_name: share`), and read the real names from the result's `names`. For a widget the campaign already has, use the name the export shows. See "Names" in [format-v2.md](format-v2.md).

A field is a form box the visitor fills in. A Form Container holds the fields and the submit button, and saves each entry to a data list. Call `list_lists` first and reuse the owner's list; the trees say `entries` as a stand-in. `list` is a node field (a key beside `settings`), not a setting.

## Sweepstakes

Use for a giveaway where people enter their details to win. Most other recipes start here.

- `header rich_text` — the title and a line about the prize
- `card container` — the box around the form
  - `form_container form_container` — `list: entries`, `submit_label`
    - `name_field field` — `field: name`
    - `email_field field` — `field: email`
    - `opt_in field` — optional email opt-in, `library_field` of type boolean
    - `agree field` — `field: agree`, `settings.required: true`
- `legal rich_text` — rules link and small print (needs the real URL from the person)

Layout, from the one real build:

- The card's `widget` style part (part names confirmed against the real build's fixture; confirm in `get_catalog`): `--ct-container-max-width`, `--ct-container-padding`, `--ct-container-margin: 24px auto`, `--ct-container-border-radius`.
- A two-column row (for example phone and state side by side) is a `container` inside the form, with its `layout` style part set to `--ct-container-grid-template-columns: 1fr 1fr` and `--ct-container-gap`.

Claims it usually carries: entry limits, one entry per person or day, thank-you text, opt-in, accept-terms, prize and rules copy. Features: none.

## Refer-a-friend

Use when entrants earn extra entries for friends who enter. Build the sweepstakes tree, then add:

- On `form_container`: `raf_enabled: true`, `raf_points`, `share_widget_name: share`, `show_modal: false`, `redirect_on_submit: false`, and node field `share_enabled: true`.
- `share share` — `share_on` (the platforms, in button order); node field `visibility.visibility_state: "1"` (starts hidden).
- `referral_note rich_text` — one line explaining the bonus, such as "+5 entries for every friend"; also starts hidden. Put the thank-you text here too.
- `after_submit action` — `triggers`: the form's "Is successfully submitted"; `actions`: Show `share` and `referral_note`. Get the exact `triggers` and `actions` shape from `get_catalog`. Setting either replaces the whole list. Put `after_submit` outside any container that starts hidden: an Action inside one never loads. Its "Is successfully submitted" trigger names the Form Container in `widget`.

Why the Action: with `show_modal: false` the builder's After Submit mode is "Use Action widgets to show results". The form shows nothing by itself in that mode, so `confirmation_msg` never appears and the Share widget stays hidden unless an Action reveals it. (You can't check the live page's behaviour from here.) You can't make a test entry. In "Not done — needs you", ask the person to make one test entry in the builder's preview and check the thank-you text and share buttons appear. Test entries count toward an entry limit.

Claims it usually carries: bonus entries per friend, a cap on bonus entries. Features: `refer_a_friend` (set `raf_enabled` only if `get_catalog` says `available: true`; otherwise report it). Points are set, so the report needs "Before you pick winners".

## Points for actions

Use when watching a video or clicking a link earns entries. This is a starting point only: a real points campaign usually needs more actions than these two. Build the sweepstakes tree, then add either or both:

- `video video` — `pfa: {form_widget_name, value}`, where `form_widget_name` is the Form Container's name.
- `buttons buttons` — node field `links`, each with `points: {form_widget_name, value}` and `new_window: true`.

Points only land after the visitor has entered that form. Features: none for the basics. Points are set, so the report needs "Before you pick winners".

## Voting or photo contest

Use when people upload an entry and others vote on it.

- `header rich_text`
- `card container`
  - `form_container form_container` — `list: entries`, `submit_label`
    - `name_field field` — `field: name`
    - `email_field field` — `field: email`
    - `title_field field` — `field: image_title`
    - `description_field field` — `field: image_description`
    - `image_field field` — `field: image`
    - `category_field field` — optional, `field: category`
- `gallery entry` — `list: entries` (the same list as the form), `disable_voting: false`, `voting_round: 1`, `voting_restrictions: ["fingerprint"]`; optional `voting_start_date` and `voting_end_date`

Use one restriction, in a one-item list. `email` needs the `email_login` feature and `fingerprint_ip` needs `ip_voting`; check `available` first. A prize contest should not use `["none"]`. Features: `upload_field` for the image field. If `get_catalog` shows it `available: false` or `null`, leave the image field out and report it. A contest with several rounds uses one gallery per round. The dates, the rounds and the weighting are in [claims-to-settings.md](claims-to-settings.md) and [traps.md](traps.md).

## Countdown or launch page

Use for a page that counts down to a launch or a draw, with no entry form.

- `header rich_text`
- `countdown countdown` — all five of `target_year`, `target_month`, `target_day`, `target_hour`, `target_minute`
- `action action` — optional; reacts to "Countdown is complete", for example to show a widget. Get the `triggers` and `actions` shape from `get_catalog`; setting either replaces the whole list

To close entries when the countdown ends, add the End date recipe below with the same moment. Set all five parts on the add: a new Countdown starts at 0 and apply refuses it. Check the date is in the future and leave `target_zone` unset. See Countdown in [traps.md](traps.md). Features: none.

## End date (entries close at a set time)

Use when the brief says the contest "ends on…", "closes at…" or "runs until…". There is no campaign end date. Instead the entry form hides itself at the end time, a "this contest has ended" message shows from that time, and the server refuses any entry sent after it. The page itself stays live and published.

Ask first, in one message, for whatever the brief left out. In the same message, say plainly that the page itself stays up after the end: only the form goes, and a closed message takes its place.

- **The end date and time.** "Ends June 30" usually means the end of that day. To include all of June 30, end at 12:00 AM (midnight) on July 1, and say so.
- **The time zone.** Offer the one the person seems to be in; never assume.
- **The closed message.** Offer a ready-made one, such as "This giveaway has ended. Thanks to everyone who entered! Winners will be contacted by email."
- **Anything else that should go,** such as an "Enter now" button or an intro line that says "Enter your name and email". Those hide the same way.

Then plan two changes, both with `operations` (`update` and `add`):

- On the widget that holds the form, node field `visibility.hidden_at`: the end time. If the Form Container sits inside a box of its own (a `card` container with a background or border), put it on that box instead, so the empty box goes too. Visibility applies to everything inside a container.
- A new `closed_message rich_text`, right after that widget in the same parent, with the message in `content` and node field `visibility.visible_at`: the same end time. Title it "Contest ended message".

```json
[{"op": "update", "widget": "card", "visibility": {"hidden_at": "2027-07-01T00:00:00-04:00"}},
 {"op": "add", "parent": null, "after": "card",
  "widget": {"ref": "closed_message", "type": "rich_text", "title": "Contest ended message",
             "settings": {"content": "<h2>This giveaway has ended</h2><p>Thanks to everyone who entered!</p>"},
             "visibility": {"visible_at": "2027-07-01T00:00:00-04:00"}}}]
```

Get the time right:

- Write both times as ISO 8601 with the time zone's offset for that date, such as `2027-07-01T00:00:00-04:00`. Work the offset out for the date itself: New York is `-04:00` in summer and `-05:00` in winter. A time with no offset is read as UTC, which is hours off.
- Leave `time_zone` unset. The offset already fixes the moment; `time_zone` only changes which zone the builder shows it in.
- After the real apply, export again. The export gives both times in UTC (ending in `Z`). Check they match, and tell the person the end time back in their own time zone.
- Both widgets must stay `visibility_state: "0"` (Normal). Starts hidden, Pop-up and Builder only clear the times.
- A Countdown to the same moment counts in the campaign's time zone (see Countdown in [traps.md](traps.md)). If the campaign's zone differs from the person's, convert before setting its `target_*` parts.

Tell the person, in the report:

- The page stays live and published. Entries stop because the form hides and the server refuses late entries.
- It works from the next publish. If the campaign is already published, they click **Publish changes** in the builder.
- The switch happens when a visitor loads the page. Someone who opened it before the end still sees the form, but an entry they send afterwards is refused with "Entries are no longer being accepted". Reloading shows the closed message.
- In the builder the form and the closed message both show. That is expected: the builder ignores the times. Judge the result on the published page, not the builder or a screenshot.
- To reopen or extend, change the time on both widgets (Visibility → Stop showing on the form, Start showing on the message).

Don't use the Form Container's `widget_hidden_msg` for the closed message: the published page doesn't show it in place of the form. Features: none.

A start date ("opens on…") is the mirror image: `visibility.visible_at` on the form's widget, and an optional "coming soon" rich text with `visibility.hidden_at`.

## Age gate ("18+", "must be 18 or older")

Use when the brief limits entry by age. Both ways below take the entrant's word for it: neither checks an ID or a date of birth. Say so plainly in the report, so the person doesn't think ages are verified.

**By default, a required "I am 18 or older" checkbox.** Add it to the Form Container, before the submit button:

- `age_check field` — `library_field: {name: "I am 18 or older", field_type: "boolean"}`, `settings.required: true`. Title it "Age confirmation".

Call `list_library_fields` first and reuse a field with that name. If the brief gives another age, use it in the name ("I am 21 or older"). The entrant can't submit without ticking it, the server checks that too, and each entry records the tick.

**When the person wants the age itself kept,** use the Age field instead:

- `age_field field` — `field: age`, `settings.min`: the minimum age, and `settings.validation_msg_min`: a friendly message such as "Sorry, you must be 18 or older to enter."

Always set `validation_msg_min`. Without it the entrant sees "The minimum value allowed is 18", which reads like a form error. Confirm both keys in `get_catalog` for the `field` type. The server refuses an age under the minimum, and each entry records the age typed.

**Either way, suggest an official-rules line,** in the rules or small print: "Open to legal residents of [where] who are 18 or older (19 in AL and NE, 21 in MS) at the time of entry." Ask where the contest is open if the brief doesn't say, and leave the state ages out if it isn't open in the US. Tell the person that winners usually confirm their age when they claim the prize.

Don't build:

- a "Are you 18 or older?" Yes/No screen before the form. It saves nothing and a reload gets round it;
- a date-of-birth check made from a Date field and Action widgets. It runs only in the visitor's browser, and the server accepts any date.

If the person asks for a real date-of-birth check, say it isn't available yet, and offer the checkbox or the Age field. Features: none.

## Photo with text over it

For a photo that fills its column with a caption on top (a hero, or an address on a venue photo):

- `photo_col container` — `style.layout`: `--ct-container-child-area: 1 / 1` (Children: Stacked), so its children share one cell, and `--ct-container-min-height` for the height. `style.widget`: `--ct-container-bg-image: asset(<id>)` with `--ct-container-bg-size: cover`. Take the id from an Image widget's `background_image_id` in the export, or from `list_media` (see [images.md](images.md)).
  - `caption rich_text` — `style.widget`: `--ct-widget-align-self: end` to sit at the bottom.

With a background image there's no Image widget to keep its own shape, so the photo fills the column's height. Use an Image widget plus the caption only when the photo must keep its full shape. Features: none.

## Starting from a template

No tool lists ShortStack templates yet. Use `create_campaign` with `template_id` only when the person gives you the template's ID, and only after they say yes to a new campaign. Otherwise start from the campaign they name, or a blank one.

## Not supported by AI authoring yet

Build only what is listed here and report the rest, under "Not done — needs you".

- **Instant win.** Build the sweepstakes form, and you may set the `instant_winner`, `instant_prize` and `non_instant_winner` messages. Never set the setup keys `instant_win`, `instant_win_v2_config_id` or `instant_win_v2_draft`. Report: the person sets up the instant win and its prizes by hand in the builder.
- **Quiz.** There is no quiz widget, and you never assemble one from Action widgets. Report: a quiz starts from a template, or a ShortStack agent builds the layout in the builder.
- **Calendar.** Calendar campaigns work in the new builder, but the calendar itself is a Smart Container whose `smart` setting only ShortStack staff can change through you. Build and edit everything around it (headline, form, images, theme). Never set `smart`. Report: the person fills in the calendar's days in its own setup panel in the builder; a new calendar campaign starts from a calendar template.
