# Сторонние библиотеки (локальные копии)

Подключаются с сайта, чтобы ТКП и разбор ТЗ работали там, где CDN заблокирован.
Если локальный файл не загрузился, страница берёт ту же библиотеку с cdn.jsdelivr.net.
Исключение — разбор ТЗ (tz.js): там основной pdf.js 5.7.284 с CDN, а локальная копия 6.x — запасная.

| Файл | Библиотека | Версия | Лицензия |
|---|---|---|---|
| pdf-lib.min.js | pdf-lib | 1.17.1 | MIT |
| fontkit.umd.min.js | @pdf-lib/fontkit (встраивание шрифтов в ТКП, tkpfonts.js) | 1.1.1 | MIT |
| pdfjs/pdf.min.mjs, pdfjs/pdf.worker.min.mjs | pdfjs-dist (legacy build) | 6.2.108 | Apache-2.0 |
| jszip.min.js | JSZip | 3.10.1 | MIT / GPLv3 |
| docx.iife.js | docx | 9.8.1 | MIT |
| three3d.min.js | three.js + GLTFLoader, OrbitControls, MeshoptDecoder — окно 3D-просмотра корпусов НВ (сборка: tools/nv/three3d_entry.js). Загружается только при открытии просмотра; запасного CDN нет | 0.187.0 | MIT |
