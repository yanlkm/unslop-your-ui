# Implementation patterns and verification

Use platform equivalents. Prefer existing components and the project’s own test harness. The examples below are adaptable patterns. They are not a certification procedure.

## 1. Follow the data before polishing it

Locate the source of truth, transformation, UI state, action and persistence. Capture a falsifiable invariant. For a payment, the rendered total, button amount and amount sent to the payment service must use the same validated quote, currency and revision. If the price changes, require another review before committing.

| State or event | Render and allow | Inspect or test |
|---|---|---|
| Initial request with no result | Stable structure and one useful loading announcement for a meaningful wait | Slow the response. No empty message or false zero. |
| Successful response with zero items | Explain genuine absence or filters. Give the relevant next action. | Clear filters separately from creating a first item. |
| Success with data | Show canonical values and active affordances | Open one specific record by keyboard and touch. |
| Refresh with existing data | Retain usable content, signal stale data where consequential | Fail the refresh. Preserve context and avoid claiming freshness. |
| Failure with no data | Specific recoverable message and retry if appropriate | Retry once. Avoid duplicate live announcements and duplicate requests. |
| Out-of-order completion | Apply only the response for the current query or revision | Request A, then B. Resolve B first. A cannot overwrite B. |
| Save pending | Preserve draft. Guard repeated activation. Indicate the affected object. | Double-activate. Check request count and actual persisted effect separately. |
| Save fails or result unknown | Keep recoverable input and explain next step. Reconcile ambiguous outcomes. | Simulate a timeout after receipt. Avoid replaying an irreversible action blindly. |
| Permission denied or expired | Explain available recovery without disclosing protected data | Check that unavailable controls do not imply access. Visual hiding is insufficient authorization. |

For a partial update, distinguish the failed region without replacing unrelated content. A loading skeleton is optional. Avoid flashing it for near-instant work. Prefer a single coherent loading treatment per independently loading region.

### Example state guard

```text
on selection change:
    revision = nextRevision()
    disable commitment for the old quote
    keep the previous amount visibly marked as updating, or hide it
    request a quote for the current selection
on response:
    ignore results and errors for any superseded revision
    if current and valid, render amount and action from the same quote
    if current and invalid, retain the selection and offer recovery
on commit:
    verify the displayed revision is current and the action is allowed
    submit the validated quote identifier through the established handler
    guard duplicate attempts and reconcile unknown outcomes with the service
```

These guards supplement server-side validation and existing idempotency contracts. Do not invent a payment endpoint. Use fakes, a sandbox, or an authorized safe test path.

## 2. Choose the correct component

- Use navigation semantics for destinations and action semantics for mutations. A chevron alone gives no accessible name.
- For a single-destination list item, one link can contain the visible title and supporting text. In a table with bulk selection, retain real cells, a dedicated checkbox, a primary link and a separate menu button. Avoid nesting interactive elements or adding a second stop on the row.
- A switch normally takes effect immediately. A checkbox can participate in a staged save. A permission change may need confirmation. Preserve the last confirmed state and announce failures.
- In a modal dialog, move focus inside, keep background content inert, support an appropriate close action and return focus logically. If a suggestion popup is open, close it before the dialog. Preserve the draft. Prefer host dialog primitives with tested behavior.
- Associate labels, help and errors with their inputs. Focus the first invalid field or a linked error summary on failed submission where appropriate. Announce asynchronous status once, without stealing focus.
- On native platforms use semantic roles, dynamic text, platform target guidance, safe-area constraints, back navigation and screen reader behavior. Verify both visible and accessibility labels after localization.

### Example of separate row actions on the web

```html
<tr>
  <td><input type="checkbox" aria-label="Select invoice 2071"></td>
  <th scope="row"><a href="/invoices/2071">Invoice 2071</a></th>
  <td>Awaiting approval</td>
  <td><button type="button" aria-label="More actions for invoice 2071">More</button></td>
</tr>
```

Supply the existing localized labels, handlers, table headers, focus styles and menu behavior. Do not copy fixture IDs or URLs into production. Test that the checkbox changes selection exactly once and only the link navigates.

### Example of a stable web layout

```css
.results {
  min-inline-size: 0;
  overflow: auto;
  scrollbar-gutter: stable;
  padding-inline-end: var(--space-3, 0.75rem);
}
.listing-photo {
  display: block;
  inline-size: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
}
```

Use the true media ratio or an intentionally reviewed crop. Set image width and height in markup when known. Constrain the scroll region where needed. Check both overlay and classic scrollbars. An overlay scrollbar can still obscure content. Avoid cropping safety information or product details.

## 3. Verify in proportion to risk

1. Reproduce the original issue with a named input. Capture the relevant state or a precise observation. Avoid personal data in artifacts.
2. Run focused existing tests, type checks and build steps when available and appropriate. A build proves compilation only. Confirm the changed screen can actually be reached.
3. Use a short real flow. Exercise the primary path, cancel, one failure and recovery. Check independent actions and backward navigation. For a local copy edit, verify meaning, wrapping and consistency instead of running unrelated scenarios.
4. Check relevant viewport widths, both sides of any breakpoint, longest supported copy, largest expected amounts and supported themes. For web, a 320 CSS pixel width and a wide desktop are useful samples. Check text resizing separately. For native, test a small device and enlarged text.
5. Use Tab, Shift+Tab, activation, dismissal and focus return where applicable. Test pointer, touch or platform equivalents. Check that sticky elements and the keyboard do not hide the focused control. Inspect accessible names and live messages when possible.
6. Compare the same state and viewport before and after. Stabilize fixtures, time and fonts for visual comparisons. Review actual renderings as well as code. Rerun failed checks after each correction and state what remains untested.

### Web accessibility anchors

- WCAG 2.2 AA normal text contrast generally requires 4.5 to 1. Large text generally requires 3 to 1 (at least 18 pt regular or 14 pt bold, or equivalent). Check the weakest background, including images and gradients. Evaluate exceptions before reporting a failure.
- Essential control boundaries, state cues and graphics generally need 3 to 1 against adjacent colors under 1.4.11, subject to exceptions. Color cannot be the sole visual cue. Inspect actual rendered colors including transparency.
- Check keyboard access, visible focus and that the focused control is not entirely hidden by author-created content. Aim for full visibility.
- 2.5.8 generally calls for a 24 by 24 CSS pixel target or a qualifying exception such as sufficient spacing. This is a minimum criterion. Use the platform’s larger touch guidance when appropriate.
- Check 200% text resizing and reflow at the equivalent of 320 CSS pixels for vertical content, accounting for exceptions such as information requiring a two-dimensional layout. Screen width alone does not establish conformance.

Consult the [WCAG 2.2 standard](https://www.w3.org/TR/WCAG22/), [WAI-ARIA patterns](https://www.w3.org/WAI/ARIA/apg/patterns/) and [MDN Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl) when the task needs exact platform details. No network access is required to use this guide.

## 4. Report observations precisely

Use “passed” only for a stated check on a named surface with the expected result observed. Use “failed” for an observed mismatch. Use “untested” for missing execution or evidence. An inspection can confirm a string or missing handler in a file without proving runtime behavior. Record both independently. If a test fails outside the change, establish a baseline before attributing the failure. Avoid percentages without a measured denominator.
