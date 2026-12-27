# Interaction

Read the cases that match the task. The numbered headings preserve the video order within the topic. The examples come from the source videos, credited in the [source index](sources.md). Timecodes and captions describe what each video shows. Adapt the decision to your product.

## UI-03 · Keep one modal dialog open at a time

The calendar stacks dialogs for a new event, guests, a group and a decision to discard it. With four layers open, what will pressing Escape close?

**Apply** — Let people find guests with suggestions in the Guests field. If creating a group takes several steps, give that task its own flow and preserve the event draft.

**Exception or risk** — Move focus into the dialog on open and keep Tab inside it. Escape should dismiss open suggestions first. When the dialog closes, return focus to the control that opened it.

**Check** — Use the keyboard to add two guests. Start a third search and cancel it. The two names and the event title should still be there.

Part 1 · 00:14 Four overlapping dialogs · 00:18 A search field inside the form

## UI-08 · Make a single-action row clickable

Linden Clinic repeats the link “View” five times. In the revised list, staff can open a record by aiming anywhere on the row with the patient’s name.

**Apply** — When a list item has one destination, use a native link with an accessible name that identifies the patient. Show a hover state and a visible focus outline. The chevron can be decorative.

**Exception or risk** — If a row includes a checkbox or menu, keep the controls separate. In a data table, preserve the cell structure and put the primary link on the person’s name.

**Check** — Open Felix’s record by mouse, touch and keyboard. The link should take one Tab stop and Enter should open the correct record.

Part 1 · 00:41 A small link at the right edge · 00:44 The whole row opens the record

## UI-09 · Study how similar products work

Petal Post moves the $64 total just above the order button. Customers can now check the amount at the point where they commit to the purchase.

**Apply** — Compare three flows that meet the same need. Record field order, price placement and the point of commitment. Write down what you think the pattern helps customers do.

**Exception or risk** — For a long checkout, also provide an earlier summary. Check that the final amount includes fees and updates when the customer changes the delivery method.

**Check** — Change the shipping method, then ask how much will be charged. The customer should be able to answer from the final action area without scrolling back up.

Part 1 · 00:47 Total above the form · 00:49 Comparison of three flows · 00:51 Total next to the order button

The comparison at 00:49 is an exercise. Validate the pattern on your own product.

## UI-20 · Use one control for equivalent settings

Supperline uses a switch, a checkbox, a dropdown and a two-option selector for four notifications. Each setting asks the same yes-or-no question.

**Apply** — For a binary setting that takes effect immediately, reuse a switch with a stable label, description and accessible state. Define keyboard behavior and what happens if saving fails.

**Exception or risk** — If users submit all changes with a Save button, checkboxes may fit better. To choose a frequency from several values, use a dropdown or radio buttons.

**Check** — Toggle each setting with the space bar. Then simulate a failed save. The control should return to the last confirmed value and explain how to try again.

Part 2 · 00:50 Four controls for one type of choice · 00:54 One switch per notification

## UI-25 · Highlight the row under the pointer

In the Lakeside Clinic schedule, the pointer can be far from the patient’s name. A subtle background connects the appointment, time and chevron on the target row.

**Apply** — Apply the hover treatment to the clickable area. If the row opens a record, change its background on hover and show a visible outline when the link receives keyboard focus.

**Exception or risk** — Hover is temporary. Give persistent selection its own cue. On touchscreens, keep the destination and essential actions visible before the first tap.

**Check** — Move through the rows by mouse and then with Tab. Open an appointment by touch. The name, time and active target should always match.

Part 3 · 00:25 No feedback on hover · 00:27 The entire row responds
