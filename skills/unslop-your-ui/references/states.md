# States and data

Read the cases that match the task. The numbered headings preserve the video order within the topic. The examples come from the source videos, credited in the [source index](sources.md). Timecodes and captions describe what each video shows. Adapt the decision to your product.

## UI-07 · Keep controls still while content loads

At Casa Marea, the room photo arrives after the form. The booking button moves away from the pointer. The second version reserves space for the photo from the start.

**Apply** — Declare image dimensions or set the aspect-ratio property. At each screen width, the placeholder should occupy the same space as the final photo.

**Exception or risk** — Check late-loading fonts, banners and prices as well. If the photo fails to load, leave its frame or a same-sized fallback in place during the interaction.

**Check** — Throttle the connection and move the pointer over “Book room.” When the image appears, the button should stay put and the click should still hit the intended target.

Part 1 · 00:35 Initial render without reserved space · 00:36 Late photo displaces the button · 00:38 Stable placeholder reserves space · 00:39 Photo fills the slot without displacement

Compare 00:35–00:36 against 00:38–00:39. Watch the same button before and after the image arrives.

## UI-10 · Separate loading from an empty inbox

The inbox briefly says “No messages yet” before conversations appear. This false empty state can make people think their messages are gone.

**Apply** — While the first request runs, show one skeleton that mirrors the avatar, name and preview. When the request finishes, display the list, a genuine empty state or an error with a Retry action.

**Exception or risk** — Keep existing conversations visible during a refresh. Hide decorative placeholders from screen readers and announce loading once if the wait is long enough to warrant it.

**Check** — Simulate a slow response, an empty inbox and a failed request. “No messages yet” should appear only after a successful response with no messages.

Part 1 · 00:53 Premature empty state · 00:55 Matching loading skeleton · 00:56 Loaded conversation list

The state at 00:53 is misleading. During a real load, show the skeleton (00:55), then the loaded list (00:56), a verified empty state or a recoverable error.

## UI-13 · Show a live indicator only when verified

Huddle gives an active call and three upcoming meetings the same green dot. In the revised list, only the meeting in progress has a dot and a Join action.

**Apply** — Drive the indicator from confirmed session data. Put “In progress” or “Started 4 minutes ago” next to “Join.” Show the scheduled time for future meetings.

**Exception or risk** — If the connection drops, stop claiming that the session is live. Show the last known update or “Status unavailable” and offer a way to refresh the list.

**Check** — Simulate a scheduled meeting, a live call, an ended call and a lost connection. The text and actions should remain accurate even without color.

Part 2 · 00:13 All meetings look live · 00:16 Only one call is in progress

## UI-23 · Standardize dates and amounts

Marlow Coffee mixes “01/05/27,” “Friday” and dates written out in full. The amount column switches between dollar signs, abbreviations and currency codes.

**Apply** — Use a shared formatter that respects locale and currency. In US English, the first row reads “Jan 4, 2027” and “$1,250.00” for a US dollar sale. Align amounts to the right.

**Exception or risk** — Keep structured values for sorting and arithmetic. Include a time zone for time-sensitive events. A calendar date without a time should stay on the same day when users change zones.

**Check** — Switch between French and US English. Check January 5, the currency and decimal places. Sorting should follow the actual dates and amounts in both languages.

Part 3 · 00:14 A different format in every row · 00:17 One convention per column
