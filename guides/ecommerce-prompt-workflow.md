# E-commerce fashion prompt workflow

These are original starter templates for apparel merchants, not entries collected from external posts. They have not been render-tested in a specific model. Use your own or licensed garment and reference images, and adapt the syntax to your image generator.

## Reference setup

- Use a clean front-facing garment photograph with enough resolution to show seams, fastenings, logos, and material.
- If available, provide separate back and detail references. Never infer back construction or hidden details from the front photo.
- Use a model reference only when you have permission to use that person's likeness.
- Choose the desired crop, lighting, and pose before generating.

## 1. Catalog front view

```text
Create a photorealistic apparel catalog image using the supplied garment as the product reference. An adult fashion model stands naturally, facing the camera, arms relaxed and slightly away from the torso so the garment shape is readable. Full garment visible, neutral warm-gray seamless background, even diffused studio lighting, natural proportions. Preserve the reference garment's exact color, silhouette, neckline, sleeve length, hem, fabric texture, closures, seams, pattern placement, and visible branding. Do not invent accessories, buttons, pockets, lettering, or garment construction. Commercial product photography, 4:5 portrait crop.
```

## 2. Editorial lifestyle view

```text
Create a realistic lifestyle fashion photograph of an adult model wearing the supplied garment in a quiet contemporary urban setting. Natural walking pose, soft overcast daylight, understated architecture and no distracting signage. Keep the product clearly visible and preserve its reference color, print scale, cut, neckline, sleeves, fastenings, and fabric characteristics. No extra layers covering the product, no invented branding, no exaggerated retouching. 4:5 portrait, consistent product identity with the catalog image.
```

## 3. Material and construction detail

```text
Create a close-up commercial product photograph of the visible reference garment detail: [collar / cuff / stitching / fastening / fabric]. Match the actual weave, color, thread, edge finish, and construction in the supplied detail reference. Soft directional light reveals texture without altering color. Shallow but sufficient depth of field keeps the relevant detail sharp. No invented seam, pattern, label, or material. Square crop.
```

## Review before publishing

Compare each generated image with the original product reference.

| Check | Pass condition |
|---|---|
| Product identity | Color, print, shape and visible branding match |
| Construction | Neckline, seams, pockets, closures and hem are unchanged |
| Material | Texture and sheen are plausible and consistent with the original |
| Model & pose | No malformed anatomy or obscured garment |
| Catalog consistency | Background, crop, lighting and color treatment are consistent |
| Accuracy | No unsupported product claims, misleading enhancements or inferred details |

Reject images with a material product mismatch. Keep original product photographs available and follow the marketplace's rules for AI-generated imagery.

## Related tools

- [Modelify](https://modelify.fit) — AI fashion imagery and virtual try-on workflows.
- [Modelify Studio](https://github.com/Pixmori/Modelify-Studio) — open-source fashion resources and garment QA utilities.
