# Format v2: a short author's guide

`get_catalog` is the source of truth for settings, widget types and style parts; this file is a map. If the two disagree, trust `get_catalog`.

## Document shape

`export_campaign` returns a format v2 document. It is JSON with `format_version: 2` and four top-level parts:

- `campaign`: `{id, name, digest, css, text_overrides, user_id, …}`. The digest marks this exact version of the campaign. `css` is custom CSS, the same text the style panel's CSS Editor edits. `text_overrides` rewords built-in messages; see "Built-in message text" below.
- `theme`: `{base_theme, tokens, types}`.
- `lists`: `[{ref, id, name}]`. Data lists (where entries are stored).
- `widgets`: the widget tree.

A widget node can hold these keys: `name`, `ref` (a new widget only), `type`, `title`, `settings`, `style`, `list`, `field`, `library_field`, `links`, `visibility`, `share_enabled`, `background_image_id`, `share_image_id`, `children`. Widgets carry no ids: they are matched by `name`. The export does carry other ids: `campaign.id` and `user_id`, `lists[].id`, theme ids and image ids. Leave those as exported and never make one up. A list with an `id` must be one of the owner's lists, and that is how an existing list is matched.

## Names

- `name` is the widget's identity and its CSS ID. A widget the campaign already has is matched by its name, whatever that name is.
- A new widget's name is automatic, exactly as when someone adds a widget in the builder: the type, then a number once that is taken (`rich_text`, `rich_text2`, `rich_text3`). You can't choose it. A `name` the campaign doesn't have is refused with a 422.
- To point at a new widget from somewhere else in the same change, give it a `ref` instead of a name. A ref follows the same rules as a name: lowercase letters, digits and underscores, starting with a letter. It can't be a name the campaign already has, and each ref is used once.
- Write the ref anywhere that change names a widget: `widget`, `parent` and `after` in operations, an Action's steps and triggers, settings that name a widget (such as `share_widget_name` and `paging_widget`), `form_widget_name` in points, a link's `target`, `href: "#<ref>"` and `action: "<ref>.trigger"`, and Rich Text merge codes such as `{{ <ref>.title }}`. The server puts the real name in before it saves.
- Custom CSS and a Code widget's content can't use a ref: apply refuses `#<ref>` there. Save the change first, then write the widget's real name.
- A ref lasts for one apply. The dry run and the real apply both return `names`, which gives the name each ref got (`{"intro": "rich_text2"}`), and both give the same names. Use those names from then on, in later changes and in your report.
- A new widget with neither `name` nor `ref` also gets an automatic name.
- `type` may be left out on a widget the campaign already has; it's taken from the stored widget with that name. A new widget needs `type`.
- A name can't be changed, and `type` can't change. To change either, you'd have to delete the widget and add a new one. That loses its stats, so tell the person first.
- `children` is allowed only on types whose catalog entry allows children. The order in `children` is the position on the page.

## References by name

- **Lists:** a Form Container's `list` is a `ref` from the top-level `lists`. Call `list_lists` first and reuse an existing list. An unknown name makes a new, empty list. When you send `operations`, a `list` ref also needs the `lists` argument on `apply_campaign`, or the server answers 422.
- **Standard fields:** `field: "email"` (also `name`, `phone`, and so on; the catalog lists them).
- **Custom fields:** `library_field: "<name>"` for one that exists (check `list_library_fields`), or `{name, field_type}` to make one.
- **Images:** `background_image_id` and `share_image_id` must be the campaign owner's. Others are cleared with a warning. Find ids with `list_media`; for a new image, the person uploads it through `open_media_library` (see [images.md](images.md)). The export adds `background_image_url` and `share_image_url` beside them; these are read-only and apply ignores them.

## Styles

`style` is `{part: {"--ct-token": value}}`. The part and token names come from the catalog.

- Per widget: in the node's `style`.
- Page-wide: `theme.tokens`.
- Every widget of one type: `theme.types`, as `{type: {part: {token: value}}}`.
- List only differences from the base theme.
- A part marked `instance_only` can't go in `theme.types`. A part marked `type_only` must.
- Values can't contain `;`, `{`, `}`, `<`, `>`, a backslash, `url(`, `expression(`, `/*` or `*/`, and can't be over 1,000 characters. A hex escape for a non-ASCII glyph (an icon font's `\e067`) is allowed.
- Background-image tokens (ending `-bg-image`) take `none`, one `url()` that points at the ShortStack media library, or `asset(<id>)` for one of the owner's media-library images. Any other server is refused.
- Text and border colours can't have transparency.

## Values

- `null` clears a key. A missing key means "leave alone".
- `settings` and `style` merge into what is there, even in replace mode. Leaving a key out never resets it.
- Numbers may be sent as text. `true` and `false` must be real booleans, not `"true"`.

## Apply

`apply_campaign` sends either a `document` or `operations`, never both. Always pass `dry_run` and, with a document, `mode`.

- A dry run saves nothing. It returns `applied`, `summary`, `operations`, `names`, `warnings`, `digest` and `undo`. `operations` and `names` show the real names new widgets will get.
- A real apply (`dry_run: false`) is one undo step and returns the new digest. Use that digest next.
- 422: every problem is listed with a path, and nothing was saved. Fix them all, then dry-run again.
- 409: the campaign changed since your export. A dry run doesn't check the digest, so the 409 comes on the real save. Export again, re-plan, and show a new dry run. Never resend the same change with just a new digest. A 409 saying someone is changing it right now only means wait a moment and resend; exporting again first is still safe.

## Replace, patch, operations

| Way | What it does |
|---|---|
| `mode: "replace"` | Campaign ends up with exactly the widgets listed. Widgets left out are deleted. Refuses a document exported from another campaign. |
| `mode: "patch"` | Never deletes or moves widgets. Changes only what you list. Accepts another campaign's export. |
| `operations` | An ordered list, all or nothing: `update`, `add` (with `parent`, `after`), `move`, `delete`, `theme`, `css`, and `text_overrides`. |

Prefer `patch` or `operations` for a campaign that already has content. Any `delete` operation, and any widget a replace would delete, ends the pre-approved exception in SKILL.md: wait for the person's go-ahead.

## Limits

2 MB per request, 500 widgets, 2,000 operations.

## Examples

Set refer-a-friend points to 5. Without `raf_enabled: true` the dry run warns, and that warning ends the pre-approved exception:

```json
{"op": "update", "widget": "form_container", "settings": {"raf_enabled": true, "raf_points": 5}}
```

Add a text block after the header, and a button that jumps to it:

```json
[{"op": "add", "parent": null, "after": "header",
  "widget": {"ref": "intro", "type": "rich_text", "title": "Intro",
             "settings": {"content": "<p>Enter to win.</p>"}}},
 {"op": "add", "parent": null, "after": "intro",
  "widget": {"type": "buttons", "title": "Jump to intro",
             "links": [{"label": "Read more", "href": "#intro", "new_window": false}]}}]
```

The result's `names` says which name `intro` got, such as `{"intro": "rich_text2"}`; the saved link points at `#rich_text2`.

`content` is the rich text key (kind html). Get the keys for other types from `get_catalog`.

`after` must name a widget directly inside `parent` (or `null` for first). A dry run does not check this, so the real apply can fail with a 422 and roll back. Read the tree in your export to pick `after`.

## Built-in message text

Error messages, waiting room text, form validation messages and other text the campaign shows on its own can be reworded, as in the Text tab of Campaign Settings. `campaign.text_overrides` is an object of message key to new text. `get_catalog` lists every key with its default text under `text_messages`, and the rules under `campaign_rules.text_overrides`.

- The object replaces the whole set. Keep the keys you aren't changing; `{}` removes every replacement; leaving `text_overrides` out keeps what is stored. The `text_overrides` operation works the same way.
- Plain text only: no HTML, `<`, `>` or `{{ }}`. Keep placeholders like `{1}` or `{max}` where that detail should still show; the dry run warns when one is left out, and when a key isn't a built-in message.
- Text set on a widget or field (its own label or message setting) wins. Change that setting instead when the brief is about one widget.
- A campaign with a Code widget that loads its own messages (`i18nSetResources`, used for multi-language campaigns) ignores these. Tell the person rather than setting them.
