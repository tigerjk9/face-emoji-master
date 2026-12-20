# vendor/mediapipe — MediaPipe Face Mesh 사본

학교 네트워크에서 `cdn.jsdelivr.net`이 막혀도 게임이 돌아가도록, `index.html`이 CDN에서 불러오는 것과
**같은 버전**의 MediaPipe Face Mesh 실행 파일을 이 저장소에 함께 둡니다.
`index.html`은 CDN을 먼저 시도하고, 실패하면 이 사본(`vendor/mediapipe/face_mesh/`)을 씁니다.

- 출처: npm `@mediapipe/face_mesh@0.4.1633559619`
  (`https://registry.npmjs.org/@mediapipe/face_mesh/-/face_mesh-0.4.1633559619.tgz`,
  shasum `f917e4448e25bc375a905d1d910f1bca450c5e23`)
- 라이선스: Apache License 2.0 (package.json의 `"license": "Apache-2.0"`).
  npm 패키지에는 LICENSE 파일이 없어 표준 Apache-2.0 전문을 [`LICENSE`](./LICENSE)에 두었습니다.
  MediaPipe는 Google이 만든 오픈소스이며, face_mesh.js 머리말에는 "Copyright The Closure Library Authors. SPDX-License-Identifier: Apache-2.0"이 있습니다.
- 파일은 수정하지 않았습니다 (패키지 원본 그대로).

## 포함한 파일 (런타임이 `locateFile`로 실제 요청하는 것만)

| 파일 | 크기 |
|------|------|
| face_mesh.js | 64,913 B |
| face_mesh.binarypb | 939 B |
| face_mesh_solution_packed_assets_loader.js | 8,928 B |
| face_mesh_solution_packed_assets.data (tflite 모델 포함) | 3,986,256 B |
| face_mesh_solution_simd_wasm_bin.js | 330,166 B |
| face_mesh_solution_simd_wasm_bin.wasm | 6,161,697 B |

빼놓은 파일: `face_mesh_solution_wasm_bin.js/.wasm`(WebAssembly SIMD를 지원하지 않는 옛 브라우저용,
약 6.4MB), 빈 파일 `face_mesh_solution_simd_wasm_bin.data`, `index.d.ts`, `README.md`.
SIMD가 없는 브라우저(예: iOS 16.4 미만 Safari)는 CDN에서만 불러올 수 있습니다.

버전을 올릴 때는 `index.html`의 `FACE_MESH_VERSION`과 이 폴더의 파일을 함께 바꿔야 합니다.
