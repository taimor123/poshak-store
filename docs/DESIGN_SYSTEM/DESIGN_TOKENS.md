# Design Tokens — Poshak

**The rule this document exists to enforce: every color and every font in the product is defined in ONE file — `src/styles/tokens.css`. Rebranding Poshak (new palette, new typefaces) means editing that single file and nothing else.**

No component, page, or email template may contain a raw hex value, an rgb()/hsl() literal, or a font-family name. They consume tokens. CI greps for violations ([CODING_RULES.md](../AI_ASSISTANT/CODING_RULES.md)).

## The token pipeline

```
src/styles/tokens.css        ← THE file. Humans edit this and only this.
        │  (CSS custom properties)
        ├─→ tailwind.config.ts      maps utilities to var(--…) — config reads tokens, never defines values
        ├─→ components               className="bg-surface text-primary" etc.
        └─→ emails (react-email)     imports the same values via tokens.ts (generated from tokens.css at build)
```

Fonts load in `src/app/layout.tsx` via `next/font` and are **assigned to CSS variables** (`--font-display`, `--font-text`). Swapping a typeface = change the import + variable assignment in one place; every component just uses `font-display` / `font-text` utilities.

## tokens.css — authoritative structure (v1 values)

```css
:root {
  /* ── 1. PRIMITIVES (raw values live ONLY here) ─────────────── */
  /* brand */
  --maroon-50:#FBF2F4; --maroon-100:#F3DEE3; --maroon-300:#C98A9B;
  --maroon-500:#8E2D4A; --maroon-700:#6E1F38; --maroon-800:#571830; --maroon-900:#3E1122;
  --gold-300:#E3C878; --gold-500:#C9A24B; --gold-700:#9A7830;
  /* neutrals */
  --ivory-50:#FBF8F3; --ivory-100:#F4EFE6; --ivory-200:#E9E1D3; --ivory-400:#B7AC99;
  --ink-600:#5C544B; --ink-900:#241F1B; --white:#FFFFFF;
  /* status */
  --green-600:#2E7D4F; --green-50:#EAF4EE; --amber-600:#B87514; --amber-50:#FBF1E2;
  --red-600:#B3261E; --red-50:#FBEAE9; --blue-600:#31608F; --blue-50:#EAF1F8;

  /* ── 2. SEMANTIC COLOR (components use ONLY these) ─────────── */
  --bg-page:var(--ivory-50);        --bg-surface:var(--white);
  --bg-surface-alt:var(--ivory-100);--bg-inverse:var(--maroon-900);
  --bg-brand:var(--maroon-700);     --bg-brand-hover:var(--maroon-800);
  --bg-selected:var(--maroon-100);  --bg-disabled:var(--ivory-100);
  --text-primary:var(--ink-900);    --text-secondary:var(--ink-600);
  --text-disabled:var(--ivory-400); --text-on-brand:var(--ivory-50);
  --text-on-inverse:var(--ivory-100);--text-brand:var(--maroon-700);
  --text-price:var(--ink-900);      --text-price-sale:var(--red-600);
  --border-default:var(--ivory-200);--border-strong:var(--ivory-400);
  --border-focus:var(--maroon-500); --accent:var(--gold-500);
  --success:var(--green-600); --success-bg:var(--green-50);
  --warning:var(--amber-600); --warning-bg:var(--amber-50);
  --danger:var(--red-600);    --danger-bg:var(--red-50);
  --info:var(--blue-600);     --info-bg:var(--blue-50);

  /* ── 3. TYPOGRAPHY ─────────────────────────────────────────── */
  /* families: values injected by next/font in layout.tsx — change fonts THERE only */
  /* --font-display: Fraunces;  --font-text: Inter;  (declared via next/font) */
  --text-display-xl:2rem/2.375rem;   --text-display-xl-lg:2.75rem/3.25rem;
  --text-display-lg:1.625rem/2rem;   --text-display-lg-lg:2.125rem/2.625rem;
  --text-heading-md:1.25rem/1.75rem; --text-heading-sm:1.0625rem/1.5rem;
  --text-body-lg:1.0625rem/1.625rem; --text-body-md:0.9375rem/1.375rem;
  --text-body-sm:0.8125rem/1.125rem; --text-label:0.8125rem/1rem;
  --tracking-label:0.04em;

  /* ── 4. SPACE / SHAPE / ELEVATION / MOTION ─────────────────── */
  --space-1:4px; --space-2:8px; --space-3:12px; --space-4:16px; --space-5:20px;
  --space-6:24px; --space-8:32px; --space-10:40px; --space-12:48px; --space-16:64px;
  --radius-sm:4px; --radius-md:6px; --radius-lg:10px; --radius-xl:14px; --radius-full:9999px;
  --shadow-card:0 1px 3px rgb(36 26 20 / 0.08), 0 4px 14px rgb(36 26 20 / 0.06);
  --shadow-sheet:0 -8px 30px rgb(36 26 20 / 0.14);
  --shadow-focus:0 0 0 2px var(--bg-page), 0 0 0 4px var(--border-focus);
  --ease-standard:cubic-bezier(0.2,0,0,1); --ease-out:cubic-bezier(0,0,0.2,1);
  --duration-fast:120ms; --duration-base:200ms; --duration-slow:320ms;
}
```

## Rules

1. **Two layers, one direction.** Primitives (§1) are referenced only by semantic tokens (§2). Components reference only semantic tokens (+ §3/§4). Changing `--maroon-700` re-skins every button; adding a component never adds a primitive.
2. **Tailwind maps, never defines.** `tailwind.config.ts` contains zero color/size literals — every entry is `var(--token)`. Example: `colors: { brand: 'var(--bg-brand)', surface: 'var(--bg-surface)' … }`, `fontFamily: { display: 'var(--font-display)', text: 'var(--font-text)' }`.
3. **Fonts swap in one place.** `layout.tsx` is the only file naming a typeface:
   ```ts
   const display = Fraunces({ subsets:['latin'], variable:'--font-display' });
   const text    = Inter({ subsets:['latin'], variable:'--font-text' });
   ```
   Replace `Fraunces`/`Inter` here → whole site re-typesets. Type scale stays in tokens.css.
4. **Dark mode readiness:** a future theme is a second `:root[data-theme="…"]` block redefining *semantic* tokens only. Until designed, no component may branch on theme.
5. **New token?** Add to this doc first (name, layer, purpose), then tokens.css, then use it. Naming: `--{concept}-{variant}` semantic names describe *role*, never appearance (`--text-price-sale`, not `--text-red`).
6. **Emails** can't use CSS vars in many clients → `tokens.ts` is *generated* from tokens.css at build (script `scripts/gen-email-tokens.ts`); never hand-edited.
7. Color meaning/contrast rules: [COLOR_SYSTEM.md](COLOR_SYSTEM.md). Scale usage: [TYPOGRAPHY_SYSTEM.md](TYPOGRAPHY_SYSTEM.md), [SPACING_SYSTEM.md](SPACING_SYSTEM.md).

## Change protocol
Editing tokens.css values (a re-brand) needs: contrast re-verification of the pairs listed in [COLOR_SYSTEM.md §Accessibility](COLOR_SYSTEM.md), a pass over `/dev/components` (every component every state), and a version note in this doc. Editing token *names* is a breaking change — codemod + PR review required.
