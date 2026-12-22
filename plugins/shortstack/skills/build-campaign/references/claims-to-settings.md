# Claims to settings

Use this in step 1 and step 3 of the workflow. `get_catalog` is the source of truth: confirm each key there for the widget type, and set it only if `available` is `true` (see [traps.md](traps.md), Feature gates). Settings go in a widget's `settings` unless the row says it's a node field (a key beside `settings`, such as `links` or `visibility`). For how a document is shaped, see [format-v2.md](format-v2.md). For settings that look right but aren't, see [traps.md](traps.md).

## Brief says → set this

| Brief says | Set | Notes |
|---|---|---|
| "+N entries for every friend" | Form Container: `raf_enabled: true`, `raf_points: N` | Needs the `refer_a_friend` feature. 0 means no points at all. Points only change the odds when winners are picked with weighting, so the report needs "Before you pick winners". |
| "…up to M bonus entries" | `raf_max_enabled: true`, `raf_max_points: M` | 0 means no cap. Once an entrant's round 1 total passes 100, the cap counts all their round 1 points. |
| Share after entering | Form Container: `share_widget_name` (the Share widget's name) and node field `share_enabled: true` on the Form Container. On the Share widget: `share_on` | `share_widget_name` needs `show_modal: false` and `redirect_on_submit: false`. Without `share_enabled: true` the Share widget does not pick up the entry. `share_on` options: `manual` `email` `facebook` `sms` `twitter` `pinterest` `linkedin` `native`; the list order is the button order. |
| "One entry per person" | `restrict_entries_by_email: true`, `restriction_repeat_type: "once"` | Needs an Email field, or a Login field set to Required: Always. With neither, nothing is limited. |
| "One entry per day" | `restrict_entries_by_email: true`, `restriction_repeat_type: "once_every"`, `restriction_entries_per_field_limit: 1`, `restriction_interval_value: 1`, `restriction_repeat_frequency: "calendar_days"` | Calendar days reset at midnight in the campaign's time zone. `"hours"` is the other choice. |
| "Up to N entries in total" (per person) | `restrict_entries_by_email: true`, `restriction_repeat_type: "max_per"`, `restriction_entries_per_field_limit: N` | Same Email or Login need as "One entry per person". |
| "First N entries only" (whole campaign) | `entry_limiting_enabled: true`, `entry_limit: N`, `entry_limit_message` | Test entries made while previewing count toward N. |
| Repeat-entry message | `no_duplicates_email_message` | With a time period, `{hh}` and `{mm}` become the hours and minutes left. |
| Thank-you text, redirect or pop-up | `show_modal: true` + `confirmation_msg` (+ `success_hide`); or `redirect_on_submit: true` + `redirect_url` + `show_modal: false` | `confirmation_msg` only shows when `show_modal: true` is set; `show_modal` is off by default, so set both. `redirect_url` needs `redirect_on_submit: true`. `success_hide` needs `show_modal: true`. Redirect and pop-up are exclusive: set `show_modal: false` when redirecting. |
| Email opt-in checkbox | Field widget with `library_field: {name: "<label>", field_type: "boolean"}` and `settings.required: false` | Call `list_library_fields` first and reuse a match. Add `initial_value: true` only if the brief says pre-ticked. |
| Must accept terms | Field widget with `field: "agree"` and `settings.required: true` | |
| Field label, placeholder, required | `label`, `placeholder`, `required` | |
| Confirm email | `require_email_confirmation: true` on the email field | |
| Show only on mobile or desktop | Node field `visibility.devices`, such as `["mobile"]` | Only works with `visibility_state: "0"`. Can't be an empty list. Leave it out for every device. |
| Button to a link or section | Buttons widget, node field `links: [{label, href, new_window}]` | `href` is `http(s)`, `#name`, `mailto:`, `tel:` or `sms:`. `action: "<action widget>.trigger"` runs an Action widget instead of following `href`. |
| Points for watching or clicking | Video `pfa: {form_widget_name, value}`; button link `points: {form_widget_name, value}` | Points land only after the visitor entered that form. A link with points needs `new_window: true`. `label` needs the `visitor_profiles` feature. Never set `token`. A Code widget's `pfa` also needs `visitor_profiles`. |
| "18+ only", "must be 18 or older" | The Age gate recipe in [recipes.md](recipes.md): a required boolean field "I am 18 or older" (`library_field: {name: "I am 18 or older", field_type: "boolean"}`, `settings.required: true`) | Use the brief's age if it isn't 18. If the person wants the age kept, use the Age field with `min` and a friendly `validation_msg_min` instead. Both take the entrant's word for it; say so. Always suggest the official-rules line, in the report or the small print: "Open to legal residents of … who are 18 or older (19 in AL and NE, 21 in MS) at the time of entry." Never a Yes/No screen or a date-of-birth check with Actions. |
| "Ends on…", "closes at…", "runs until…" | The End date recipe in [recipes.md](recipes.md): node field `visibility.hidden_at` on the form's widget, plus a closed message with `visibility.visible_at` | Ask for the date, time, time zone and closed message first. Times are ISO 8601 with an offset. The page stays live; entries stop because the form hides and the server refuses late entries. |
| Voting dates | Entry Display: `voting_start_date`, `voting_end_date`, text like `"2026-1-05 9:00"` | Needs voting on (`disable_voting: false`). Read in the campaign's time zone. To include all of the last day, end at 0:00 the next day. Leave `voting_time_zone` unset. |
| Reword a built-in message (an error, the waiting room, a validation message) | `campaign.text_overrides: {"<key>": "<new text>"}` | Keys and default text are `text_messages` in `get_catalog`. Send the whole set: keys left out are removed. See "Built-in message text" in [format-v2.md](format-v2.md). |
| Page colours and fonts | `theme.tokens`: `--ct-color-primary`, `--ct-color-secondary`, `--ct-color-background`, `--ct-color-text`, `--ct-font-family-heading`, `--ct-font-family-body`, `--ct-font-size-base`, `--ct-radius-base` | Confirm the names in `get_catalog` under `theme.tokens`; a name it doesn't list is refused. |

## No setting — report it, never guess

Each one goes in the report under "Not done — needs you", with what you did instead.

- **Prize value ("win a $500 kit"):** put it in `rich_text.content` copy only. Nothing in the campaign records a prize value.
- **Official rules link:** a link inside `rich_text.content`, or a link on a Buttons widget. If the brief gives no URL, ask for it. Never invent one.
- **Instant win prizes:** the Instant Win setup is refused: `instant_win`, `instant_win_v2_config_id` and `instant_win_v2_draft`. Report: set prizes up in the builder by hand. The messages `instant_winner`, `instant_prize` and `non_instant_winner` are plain text on the Form Container and may be set.
- **Weighted odds:** chosen when winners are picked, not saved in the campaign. Say so in "Before you pick winners".
- **Publishing, choosing or changing a widget's `name` (its CSS ID):** no tool. New widgets get automatic names, as in the builder. Report each. (Images can be added: see [images.md](images.md).)
- **Builder limits:** a single "Full name" field layout, a badge or pill style, a gradient page background (an image background works: see [images.md](images.md)). Report these as things the builder can't do.
