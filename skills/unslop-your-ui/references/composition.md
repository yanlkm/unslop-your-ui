# Composition

Read the cases that match the task. The numbered headings preserve the video order within the topic. The examples come from the source videos, credited in the [source index](sources.md). Timecodes and captions describe what each video shows. Adapt the decision to your product.

## UI-12 · Use a consistent set of navigation icons

Pocketbook pairs a flame with bills and a rocket with savings goals. These symbols imply urgency or excitement that the underlying data may not support.

**Apply** — Choose icons with similar stroke weights, visual sizes and levels of detail. A receipt can represent bills. Keep the label visible and hide redundant icons from assistive technology.

**Exception or risk** — Emoji work well for reactions chosen by the user. For an icon-only button, provide an accessible name that describes the action, such as “Open settings.”

**Check** — Check row alignment on two operating systems. With a screen reader, each destination should be announced once without an extra emoji description.

Part 2 · 00:08 Emoji with ambiguous meanings · 00:11 A consistent icon family

## UI-15 · Allow room for the scrollbar

At Nook and Beam, the vertical scrollbar covers the ends of the prices. The last digit matters when a customer is checking an order.

**Apply** — Let the browser handle scrolling. In a height-limited region, try overflow: auto and scrollbar-gutter: stable to reserve space for classic scrollbars from the start.

**Exception or risk** — An overlay scrollbar may still cover the edge. Allow enough padding at the end of each row. Keep the scrollbar usable and make sure keyboard users can scroll the region too.

**Check** — Test always-visible and overlay scrollbars. At 200% zoom, scroll to the final item and check every digit of each price.

Part 2 · 00:24 The last digits are clipped · 00:26 Every price stays readable

## UI-17 · Limit the number of type sizes

The appointment screen starts with seven annotated text sizes. The revision groups the date, salon and price at the same level of emphasis.

**Apply** — Define text styles by role. For an initial web mockup, try a 24 px title, 18 px primary details and 16 px supporting text. Adjust the scale to the typeface and available width.

**Exception or risk** — These sizes are starting points for this guide. Use relative units, weight and spacing to distinguish groups. Heading structure should remain clear with visual styles disabled.

**Check** — Enlarge the text to 200% and try a long date. The time, address and price should stay readable without overlapping text or a clipped button.

Part 2 · 00:35 Seven annotated sizes · 00:37 Three reading levels

## UI-21 · Show what guests are booking

Harbor Stays shows three variations of a sun above colored hills. Guests cannot tell what the city apartment looks like or what surrounds the cabin.

**Apply** — Choose a photo that answers a booking question. For an apartment, show the main room. For a remote cabin, show the building in its surroundings. Keep a consistent aspect ratio across the list.

**Exception or risk** — An illustration can explain a concept. For a listing, check that the photo matches the property and that you have permission to use it. If there is no photo, say “Photo unavailable.”

**Check** — Hide the titles. What differences between the properties can you identify with confidence? Check that alternative text conveys useful details missing from the title.

Part 3 · 00:04 Three versions of one illustration · 00:07 Recognizable places

## UI-28 · Group related details with spacing

Tidewater outlines the panel, sections, rows and individual values. The price per kilowatt-hour looks editable even though the screen displays a read-only bill.

**Apply** — Remove outlines from read-only values. Give each group a heading, align labels left and values right, and add more space between groups than between rows in the same group.

**Exception or risk** — Preserve the cues people use to recognize inputs and keyboard focus. In a dense table, a subtle divider can help readers follow a row across its full width.

**Check** — Ask for the price per kilowatt-hour and the last bill total. If readers mix up the groups, adjust the spacing or add a divider where the confusion occurs.

Part 3 · 00:40 Outlines at every level · 00:43 Two distinct sections

## UI-29 · Keep content width stable across tabs

In Pinebank, Cards is narrower than Overview. Switching tabs forces readers to find the start of the rows and the position of the amounts all over again.

**Apply** — Use one shared container for related views. Reuse its side margins and maximum width at each screen size. The dotted lines in the video mark the edges to compare.

**Exception or risk** — A long article may need a narrower reading column than a data table. Keep navigation landmarks stable and change only the width of the region that needs it.

**Check** — Keep the window width fixed and switch between Overview, Cards and Settings. Overlay the screenshots. Headings and row ends should follow the same guides.

Part 3 · 00:46 Margins vary by tab · 00:48.3 Tabs share the same guides

## UI-30 · Align form fields to a shared grid

In New client, the Contact field starts farther right than Company. Phone and the button follow yet other guides. Those offsets imply a hierarchy that does not exist.

**Apply** — Place the title, labels, fields and button in one column. Set padding on the container and use one consistent gap between groups. Align the far edges of the fields as well.

**Exception or risk** — Indentation can show a dependency, such as an option that reveals related fields. Use logical margins to respect the reading direction of each language.

**Check** — Turn on layout guides, lengthen the labels and trigger a validation error. The field edges should remain aligned when text wraps to multiple lines.

Part 3 · 00:52 Offsets without a clear purpose · 00:54 One shared starting edge
