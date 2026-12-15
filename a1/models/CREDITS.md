# Models

## Sofa and car

Both come from the Khronos glTF Sample Assets (https://github.com/KhronosGroup/glTF-Sample-Assets).

- **sofa.glb**: "Sheen Wood Leather Sofa" (https://github.khronos.org/glTF-Assets/model/SheenWoodLeatherSofa).
  (c) 2024 Darmstadt Graphics Group GmbH, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Eric Chadwick for improvements.
  Original asset (c) 2021 Fran Calvente, CC0 (Polyhaven, sofa_03).
- **car.glb**: "Car Concept" (https://github.khronos.org/glTF-Assets/model/CarConcept).
  (c) 2024 Darmstadt Graphics Group GmbH, CC BY 4.0. Eric Chadwick for model and textures.
  Started from a public domain model by Unity Fan (Sketchfab, CC0).

Textures were resized to at most 1024 px and stored as WebP, and the geometry was compressed with meshopt, so each file is under 2 MB. The shapes and units are unchanged. The sofa is 2.73 x 1.12 x 0.92 m. The car is 2.54 x 1.15 x 4.36 m. Both sit on the floor and are used at that size.

## Spacecraft

These files are NASA 3D Resources models. NASA’s media guidelines say this material is generally not subject to copyright in the United States, and NASA should be acknowledged as the source. The models are used here for a size comparison.

| File | NASA page | What the scene does with it |
|---|---|---|
| ingenuity.glb | https://science.nasa.gov/3d-resources/ingenuity-mars-helicopter/ | Scaled so the height is 0.49 m, the height on the NASA fact sheet. |
| hubble.glb | https://science.nasa.gov/3d-resources/hubble-space-telescope-a/ | Scaled so the longest side is 13.2 m, the length NASA lists. Source credit on the NASA page: DigitalSpace Corporation. |
| webb.glb | https://science.nasa.gov/3d-resources/james-webb-space-telescope-a/ | Scaled so the longest side is 21.2 m, the sunshield length NASA lists (21.197 m). Mesh merging keeps draw calls low for FPS. |

The Draco decoder in `public/draco/` is part of three.js and is only there so these compressed models can open.
