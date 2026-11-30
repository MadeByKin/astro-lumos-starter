# Sources and licensing

Based on [Lumos for Astro](https://github.com/lumosframework/lumos-for-astro). The integrated baseline is Lumos 1.0.5, commit `bbe33fd0a364801a551d69897b8c737d964ee036`, with Astro 7.4.13. The current baseline is recorded in `package.json`; see [maintenance](maintenance.md) for upgrades.

The Lumos MIT license is retained in `LICENSE`. Starter additions include the shared motion runtime, scoped cleanup, demo pages, diagnostics, scaffolding, skills and checks. Alpacka and GSAP are pinned dependencies with their own licenses; GSAP uses its standard license.

The bundled Inter font ships with its [SIL Open Font License](../public/licenses/inter.txt). Astro copies this notice to `/licenses/inter.txt` in production.

The production build writes the notices for bundled browser dependencies to `/licenses/browser-dependencies.md`, including the versions of Astro, GSAP, HLS.js and Alpacka used by the starter.

Implementation references:

- [Lumos documentation](https://lumosframework.com/docs/)
- [Alpacka Scroll](https://www.npmjs.com/package/@alpacka/scroll)
- [GSAP context and cleanup](<https://gsap.com/docs/v3/GSAP/gsap.context()/>)
- [Astro browser scripts](https://docs.astro.build/en/guides/client-side-scripts/)
- [Astro transitions](https://docs.astro.build/en/guides/view-transitions/)
- [Federico Valla’s Webflow setup](https://github.com/vallafederico/webflow-dev-setup), an architectural reference. See the [capability comparison and recipes](federico-comparison.md).

The HLS components adapt the two user-supplied Osmo Supply resources, “Bunny HLS Background Video” and “Custom Bunny HLS Player (Advanced)”. Their source-resource license is separate from the inherited Lumos MIT license; retain the applicable Osmo usage rights when reusing these adaptations. HLS.js is an Apache-2.0 dependency. The showcase stream and poster are external sample assets from those resources, not bundled client assets.
