# blankpage-brands

Brand files for Blankpage's brands, read by the SEO system
(denisso123/seo-engine). One folder per brand under `brands/`:

```
brands/garcon/
  brand.md     how the system runs the brand
  context.md   what the brand sells, to whom, and against whom
  voice.md     how the brand writes, and the facts it may claim
```

The format and the brand file check live in seo-engine, in
`ours/brands/`. Every pull request that touches `brands/` runs the check
(`.github/workflows/brands-check.yml`); a brand runs only once its
folder passes.
