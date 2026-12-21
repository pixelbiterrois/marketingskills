# French Copy: Conventions for Local Businesses in France

Load when the page, brand or audience is French. Write natively in French; do not translate an English draft. All rules in `SKILL.md` and `ai-tells.md` still apply, with the French equivalents below.

## Register

- **Vous** by default for local businesses and B2B. Use **tu** only if the brand already does (check the existing site and social posts) and hold one register on the whole page, including buttons and error messages.
- Short, concrete, local. Name the town and the real service ("Création de sites internet à Béziers"), not an abstract promise.
- Avoid inclusive writing with the point médian (`client·e·s`): it is discouraged in official French usage and breaks screen readers. Prefer neutral wording ("votre clientèle", "toute personne qui..."). Ask the client if they want otherwise.

## Typography (the most common visible errors)

| Rule | Correct | Wrong |
|------|---------|-------|
| No-break space before `:` `;` `!` `?` `»` and after `«` | `Prêt ? Appelez-nous : 04 67 00 00 00` | `Prêt? Appelez-nous: ...` |
| Guillemets for quotes | `« Un site sobre »` | `"Un site sobre"` |
| Price: space before €, comma for decimals | `890 €`, `59,90 €`, `1 200 €` | `€890`, `59.90€`, `1,200 €` |
| Percent: space before % | `20 %` | `20%` |
| Capitals | `Création de sites à Béziers` (capital on first word and proper nouns only) | `Création De Sites À Béziers` |
| Accents on capitals | `À propos`, `École`, `État` | `A propos`, `Ecole` |
| Dates and months | `21 décembre 2026`, `lundi` | `21 Décembre 2026`, `Lundi` |
| Ordinals and numbers | `1er`, `2e`, `n° 5` | `1ère`, `1st`, `no 5` |
| Phone | `04 67 00 00 00` | `04.67.00.00.00` or `0467000000` |

In HTML, use `&nbsp;` (or a CSS rule) so the space never breaks at a line end. Ligatures: `œuvre`, `cœur`, `sœur`.

## Headlines and buttons

- Headline in sentence case, one idea, no final period. Verb in the infinitive or imperative: `Obtenez un site qui vous ressemble`.
- Buttons name the action and the result: `Demander un devis gratuit`, `Appeler maintenant`, `Réserver une table`, `Prendre rendez-vous`. Avoid `Cliquez ici`, `En savoir plus` alone, `Soumettre`.
- Keep English only when it is the term customers use (`SEO`, `e-mail`, `WhatsApp`); otherwise use the French word (`référencement`, `avis clients`, `fiche Google`).

## French AI tells to check

Treat these as patterns to rewrite from facts, not a banned list: `Découvrez`, `Plongez dans`, `Révolutionnez`, `à l'ère du numérique`, `dans un monde où`, `n'attendez plus`, `solution clé en main`, `au cœur de`, `bien plus qu'un...`, `sur mesure` used with no detail, tricolons ("simple, rapide et efficace"). English-shaped calques also read as machine text: `adresser un problème`, `supporter` for `prendre en charge`, `éventuellement` used for `finalement`.

## Claims and legal wording (flag, do not decide)

These are risk flags, not legal advice. Check the current text on Légifrance or with the DGCCRF before stating any of them as fact.

- B2C prices must be shown TTC. A business under the micro-entrepreneur VAT franchise writes `TVA non applicable, art. 293 B du CGI` on quotes and invoices; "HT" on a page is appropriate for B2B offers only.
- `Gratuit`, `garanti`, `n° 1`, `meilleur`, `sans engagement`: each needs a real, stated condition or source (misleading commercial practices rules). If missing, flag `[NEED: preuve ou condition]` instead of writing it.
- Customer reviews: only real ones, with the date and the source (Google, Facebook). Never invent or paraphrase a testimonial. See `seo-audit` for review markup rules.

## SEO fit for local pages

- Title about 60 characters: `Service à Ville | Marque`. Meta description about 155 characters, with a reason to click and the town.
- One H1 per page, with service and town in natural French. Do not repeat the town in every sentence; mention nearby communes once where they are served.
- Local proof beats adjectives: real address, hours, photos of the premises, number of Google reviews, years of activity, named neighbourhoods or markets.

## Sources and assumptions

Typography follows the usual French rules (Imprimerie nationale's lexicon and the Académie française's guidance). Legal items are general reminders and were not re-verified against the live texts in this release. Assume the client's own existing wording wins over these defaults.
