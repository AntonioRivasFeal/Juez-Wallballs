# Juez de wall balls

Prototipo web que analiza wall balls de Hyrox con MediaPipe Pose Landmarker
y decide si cada sentadilla llega por debajo del paralelo del fémur.

Funciona con la cámara en directo o con un vídeo grabado de lado.

## Estructura
- `index.html` — la app (interfaz y lógica)
- `vision_bundle.mjs`, `wasm/` — MediaPipe Tasks Vision 0.10.21
- `model/pose_landmarker_full.task` — modelo de pose

## Despliegue en Cloudflare Pages
Conectar este repositorio en Workers & Pages → Create → Pages → Connect to Git.
- Framework preset: None
- Build command: (vacío)
- Build output directory: `/`

Cada push a `main` se publica automáticamente.

## Probar en local
`npx serve .` y abrir http://localhost:3000
