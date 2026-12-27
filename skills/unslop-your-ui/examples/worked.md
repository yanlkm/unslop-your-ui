# Three worked decisions

These are fictional tasks and examples of expected output. They make no claims about tests performed on a real product.

## 1. Audit from a screenshot

**Request.** “Review this French checkout. No code changes.” The screenshot shows “Total 42,00 €”, “Express + 6,00 €”, an arrival date and “Confirmer”.

**Useful answer in French**

**Priorité critique · Montant à confirmer.** L’écran indique un total de 42,00 € avant d’afficher un supplément de 6,00 €. La date d’arrivée aide à choisir la livraison, je la garderais. La capture ne permet pas de savoir quel montant sera débité.

Si les 42,00 € correspondent aux seuls articles et que les frais s’ajoutent, afficher ce récapitulatif près du bouton.

| Libellé | Valeur |
|---|---:|
| Articles | 42,00 € |
| Livraison express · 12 juin | 6,00 € |
| **Total à payer** | **48,00 €** |

Utiliser « Payer 48,00 € » si le clic déclenche le paiement ou « Vérifier la commande » si une autre étape suit. Vérifier la logique des frais avant toute modification. Si les 42,00 € incluent déjà la livraison, corriger la décomposition sans additionner les frais deux fois.

**Test à réaliser.** Passer de la livraison express à la livraison gratuite. Pour le premier scénario, le montant de l’écran, celui du bouton et la demande de paiement doivent passer ensemble de 48,00 € à 42,00 €. Refaire le test avec une réponse tardive de l’ancien devis.

**Why this works.** The amount displayed is evidence. The billable total is a question for the underlying quote. Rules 09, 16, 23 and 26 support a decision without inventing backend behavior.

## 2. Create a mobile-first field tool

**Request.** “Design the screen a bicycle mechanic uses to start the next repair, often with gloves on and unreliable reception. Our shop uses cobalt and cream.”

**Decision.** Use a work queue ordered by promised pickup, with an exceptional overdue row and a large start action. A timeline is useful for capacity planning, but a queue lets a mechanic identify the next repair and its parts status in one scan. Keep the existing cobalt as the action color. Give the queue a visual identity through large workshop ticket numbers and a restrained receipt-like rhythm.

**Buildable outline.** All values below are sample data.

1. Header “Repair queue” with a persistent “Last synced 09:12” when stale. Filter “Ready to start” keeps its selection on return.
2. First row “Ticket 084 · Cargo bike”, “Brake pads · Parts ready”, “Pickup 10:30”. Label overdue work explicitly. Use a single “Start repair” action for the selected ticket. Keep “Details” a separate destination.
3. Below it, show other tickets with reason-first text for blocked work. Use aligned pickup times on large screens. At narrow widths, stack secondary details under the ticket number. Preserve order and selected ticket.
4. On start, disable duplicate submissions and show progress on that ticket. If another mechanic has already claimed it, explain who owns it when permitted and refresh the queue. If offline starts are unsupported, keep details readable and explain why starting is unavailable. Never claim a successful assignment until confirmed.

**Acceptance.** In a narrow view with larger text, identify the next ready ticket, open details and return without losing position. Simulate a competing claim and a connection drop. Only a confirmed start may mark the ticket in progress. Check target sizes using the device’s touch guidance.

## 3. Refactor an interactive table

**Request.** “Fix accidental navigation when I select invoices. Keep the look.”

**Baseline to inspect.** A parent row click handler may be handling bubbled checkbox clicks. First reproduce the interaction and inspect the actual event path. Preserve sorting, bulk selection, keyboard navigation, scroll restoration and existing routes.

**Patch plan for that confirmed cause.** Remove navigation from the row handler. Keep an actual link in the invoice-number cell. Retain the labeled checkbox and menu as siblings, preserving the existing handlers. Keep the shared row styling and use focus-within only as a supplemental visual cue. If a truly single-action list elsewhere relies on a full-row link, leave it intact.

| Input | Expected result |
|---|---|
| Click the checkbox label, then press Space while focused | Selection toggles once per activation. The route stays unchanged. |
| Press Enter on the invoice link | Its detail page opens once. Back restores the list. |
| Open and dismiss the row menu | Selection and route are unchanged. Focus returns to the menu trigger. |
| Navigate with touch or keyboard only | Each action remains discoverable without hover. |

A real implementation task requires the actual edit and a report of checks run. This example only explains the intended behavior. Rules 08 and 25 can lead to different target sizes on a multi-action row and a single-destination list.
