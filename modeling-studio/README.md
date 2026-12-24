# Modling Studio

A standalone browser-based 3D modeling and texture-painting workspace.

## Run it
Serve this folder with a local static web server and open its index page. The editor uses ES modules and import maps, so a local server is recommended instead of opening the HTML file directly.

## First milestone features
- Three.js 3D viewport, perspective camera, grid, axes, lighting, and transform gizmos.
- Unity-style navigation: RMB + WASD fly/look, MMB pan, Alt + LMB orbit, wheel zoom. A toggle in the camera help dialog switches fly-look to LMB; selection and paint use LMB when RMB look is active.
- Object, Edit, and Paint modes.
- Primitive creation: cube, plane, sphere, icosphere, cylinder, cone, torus, capsule, circle, ring, dodecahedron, and torus knot.
- Triangle-face selection and basic face extrude, inset, and delete; whole-mesh triangle subdivision and normal flipping.
- UV-based painting with brush, eraser, spray, fill, line, rectangle, and eyedropper; 1024 × 1024 canvas texture per mesh.
- Transform gizmos, object properties, material color/metalness/roughness/wireframe, duplicate/delete, undo/redo, project JSON save/load, texture PNG export, and FBX export.
- Categorized toolbox with more than 100 entries. Items marked SOON are future extension points, not completed features.

## Keyboard shortcuts
| Shortcut | Action |
|---|---|
| W / E / R | Move / Rotate / Scale gizmo |
| Tab | Toggle Edit mode |
| 1 / 2 / 3 | Vertex / Edge / Face selection |
| Ctrl + E | Extrude selected face |
| Ctrl + D | Duplicate object |
| Ctrl + Z | Undo |
| Ctrl + Shift + Z | Redo |
| F | Frame selected |
| P | Paint mode |
| Delete | Delete selected object |

## Implementation notes
This initial milestone uses Three.js 0.170.0 from jsDelivr. FBX export uses the pinned `@needle-tools/fbx-exporter` ESM build, with `fflate` supplied through the import map. Mesh editing operates on triangle faces, so it is a functional starting point rather than a complete ProBuilder replacement. Painting uses each geometry's UV coordinates.

## Interaction references
- Unity Scene View navigation: https://docs.unity3d.com/Manual/SceneViewNavigation.html
- Unity ProBuilder package manual: https://docs.unity3d.com/Packages/com.unity.probuilder@latest/
- Three.js docs: https://threejs.org/docs/
- Three.js FBXExporter: https://github.com/mrdoob/three.js/tree/dev/examples/jsm/exporters/FBXExporter.js
