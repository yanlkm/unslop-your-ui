# Design decisions

Use this for substantial creative work. Pick the decisions that matter to the current screen. Keep the product’s own design language when one exists.

## Find the shape of the task

Finish the sentence “When ___ happens, ___ must be able to ___, and know it worked because ___.” Identify the object that should dominate the screen. Choose a structure that makes the hardest comparison or decision easier.

| Job | Useful first composition | A different option worth testing | Deciding question |
|---|---|---|---|
| Resolve exceptions | Sorted queue with visible reasons and next steps | Timeline grouped by deadlines | Does severity or time determine the next action? |
| Compare options | Matrix with aligned attributes and stable names | Guided shortlist with a summary | Are the differences standardized or personal? |
| Inspect and edit records | Master list plus inspector with preserved selection | Dedicated detail view with return position | How much space does the edit require? |
| Discover a physical product | Image-led catalog with price and availability | Search-first list with compact thumbnails | Is appearance or a specific attribute decisive? |
| Create something | Canvas and contextual tools with persistent work | Progressive editor with a live preview | Is exploration or sequential completion central? |
| Commit money or data | Review near the final action with reversible edits | Short staged flow with a persistent summary | When can the true consequence be calculated? |

When multiple approaches look viable, compare them on the same task, failure mode, narrow view and maintenance cost. Choose one and carry it through. Offer multiple options only if requested or a consequential choice needs the user.

## Build a visual identity from the content

1. **Find a real anchor.** A property photo, a shift grid, a route line, a product label or a carefully set headline can organize the screen. Replace interchangeable “hero + metrics + cards” structures when the content suggests something more useful.
2. **Choose a visual relationship.** An editorial catalog can use a large asymmetric image and restrained captions. An operations tool can use compact, aligned rows and tabular digits. A children’s workshop can use hand-drawn markers around real work samples. Reuse an existing brand motif before inventing one.
3. **Set roles before values.** Map surface, primary text, muted text, focus, selected, warning and error to local tokens. Define heading, body, label and numeric roles. Reduce one-off values. Keep semantic colors distinct from brand expression. Check elevated, pressed and disabled states in supported themes.
4. **Use spacing as structure.** Put a field closer to its label than to the next field. Align decision-critical values. Reduce unnecessary boxes. Preserve boundaries around edit regions, selected objects, form inputs and focus. Use optical alignment when glyph bounds mislead.
5. **Edit at two scales.** At thumbnail size, identify the purpose and the first action. At reading size, check labels, line lengths, precise values and errors. If everything demands attention, remove a competing accent. If everything looks interchangeable, strengthen the content anchor.
6. **Make movement informative.** Show where an object moved, how a panel relates to its trigger, or whether the system responded. Preserve control position. Offer a reduced-motion path with the same information. A transition should never gate a necessary action.

## Decide what changes with space

Describe the constraint that triggers a layout change. Test just below and above it. Keep DOM or native reading order meaningful when the visual layout changes.

- **Wide:** align repeated values. Keep the object and its inspector visible when useful. Cap reading width within the shared container.
- **Narrow:** preserve identity, price, deadline, exception and the next step. Move optional details into a disclosure with a meaningful label. Keep controls reachable with a software keyboard. A summary should not hide fees or errors.
- **Dense data:** if column comparison matters, preserve table semantics and allow contained horizontal scrolling with visible cues. If the task is one-record triage, a labeled list may work better. Keep sort, filters and selected record across the transition.
- **Large type and other languages:** allow line breaks and natural height. Check a long name, plural form, empty translation, currency, right-to-left flow if supported and a very large number. Use logical edges. Mirror directional icons only where their meaning changes.
- **Platform:** adapt to the host. A desktop command may have a shortcut and a menu. A touch interface needs a visible or discoverable equivalent. Use platform back behavior and preserve unsaved work.

## Resolve collisions

| Pressure | Resolution | Proof to seek |
|---|---|---|
| Clean export form vs novice guidance | Keep format-specific help next to the choice. Remove generic narration. | A novice can choose a spreadsheet without leaving the form. |
| One prominent action vs two independent tasks | Give each region a clear owner. Avoid two competing irreversible actions in one decision. | A reader can predict the object affected by each button. |
| Fewer badges vs operational sorting | Keep a plain status column and usable filters. Accent exceptions only. | Sort and identify a late item with color disabled. |
| Clean list vs selectable rows | Give the record a named link. Keep selection and menus independent. | Selection never opens the record. A keyboard reaches both. |
| Fixed widths vs reading comfort | Stabilize shell and headings. Let prose and tables use task-specific inner widths. | Switching views preserves landmarks at the same viewport width. |
| Strong brand vs contrast | Keep character in illustrations, type, rhythm or a protected background region. | Text and controls stay legible in every exposed state. |
| Fewer dialogs vs irreversible loss | Prefer in-context undo when truly reversible. Otherwise provide a clear scoped confirmation with a safe exit. | Cancel leaves the draft intact. Confirm affects precisely the named object. |

## If a design specification is the deliverable

Include the purpose and user, ordered regions, real copy, component roles, data source or fixture status, input and state transitions, adaptations, recovery paths and observable acceptance tests. Define what stays unchanged. Give exact dimensions only where justified by the platform, measured layout or project tokens. Label suggested values as provisional.
