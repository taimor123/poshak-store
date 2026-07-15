# Form Handling — Poshak

One stack for every form: **react-hook-form + zod resolver + server action**, with the same zod schema validating on both sides. Schemas live in `lib/validation/` — the single definition of every field rule ([VALIDATION_RULES.md](../BACKEND/VALIDATION_RULES.md)).

## The pattern

```ts
// lib/validation/checkout.ts (shared)
export const checkoutSchema = z.object({
  phone: zPakPhone,            // normalizes to +923…
  email: z.string().email(),
  name: z.string().min(2).max(80),
  line1: z.string().min(10).max(200),
  city: z.string().min(1, 'Select your city'),
  notes: z.string().max(200).optional(),
  paymentMethod: z.enum(['COD']),          // widens post-launch
});
// client: useForm({ resolver: zodResolver(checkoutSchema) })
// server action: checkoutSchema.parse(input)  ← still validates; client is convenience, server is law
```

## Behavior rules

| Concern | Rule |
|---|---|
| Validation timing | On blur per field; on change only after a field has erred once ("reward early, punish late") |
| Error display | Inline below field (`--danger`, icon, `aria-describedby`); failed submit adds a summary banner linking the first error and scrolls to it |
| Labels | Always above the field; placeholder = example only ("0300 1234567"), never the label |
| Submission | Button: spinner + label retained + locked (no double submit); whole form `fieldset disabled` while pending |
| Server errors | Action's `fieldErrors` map back into RHF via `setError`; non-field errors → form-level banner |
| Persistence | Checkout persists to sessionStorage on change (debounced 500ms), restores on mount, clears on success ([CHECKOUT_FLOW.md](../ECOMMERCE_CORE/CHECKOUT_FLOW.md)) |
| Unsaved changes | Admin forms guard route-leave with a confirm dialog when dirty |
| Phone input | `inputmode=tel`, spaces/dashes stripped, normalized display `0300 1234567`, stored `+923001234567` |
| Money inputs (admin) | Entered in rupees, converted to paisa at the boundary — the form never holds paisa, the API never sees rupees |
| Selects w/ many options | City picker = searchable combobox (keyboard + a11y per [ACCESSIBILITY_GUIDELINES.md](../UX_UI/ACCESSIBILITY_GUIDELINES.md)) |
| File inputs | `ImageUploader` component only — validation client-side first (type/size/aspect), authoritative re-check server-side ([FILE_UPLOAD_SECURITY.md](../MEDIA/FILE_UPLOAD_SECURITY.md)) |

## Complex form notes
- **Product form (admin):** one RHF form, sections not steps; category change triggers confirm ("re-maps attributes") then dynamic schema swap (stitched ↔ unstitched via discriminated union `z.discriminatedUnion('mode', …)`).
- **Size-chart override editor:** cell edits tracked as a sparse diff map; reset-cell removes the key — mirrors the storage model ([SIZE_SYSTEM.md §Level 3](../FASHION_DOMAIN/SIZE_SYSTEM.md)).
- **Autofill:** correct `autocomplete` attributes throughout (`tel`, `email`, `name`, `address-line1`, `postal-code`) — Pakistani users on Chrome rely on it.

## Forbidden
Uncontrolled ad-hoc `<form>`s outside the pattern · duplicating a rule client-only or server-only · disabling browser autofill · clearing a form on failed submit · toast-only errors for field problems.
