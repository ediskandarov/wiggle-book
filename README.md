# Wiggle Book

Приёмы анимации стикеров · Sticker animation moves

**[Открыть · Open](https://ediskandarov.github.io/wiggle-book/)**

![36 приёмов анимации: плоский вектор и 3D](og.png)

**Русский.** Интерактивная шпаргалка для тех, кто рисует и анимирует стикеры. 36 приёмов в девяти группах: от тайминга и сжатия до облёта камеры и бесконечного зума.

- Один и тот же приём рядом в плоском векторе и в 3D.
- Четыре модели, ползунки, готовые характеры, просмотр по кадрам.
- Готовая фраза для ИИ-агента: собирается из текущих настроек, учитывает ограничения формата TGS.
- Частая ошибка и происхождение каждого приёма со ссылкой на источник, где он нашёлся.

**English.** An interactive cheat sheet for people who draw and animate stickers. 36 techniques in nine groups, from timing and squash to camera orbit and infinite zoom.

- The same technique side by side in flat vector and in 3D.
- Four models, sliders, presets, frame-by-frame view.
- A ready-made prompt for an AI agent, built from the current settings and aware of the TGS format limits.
- A common mistake and the origin of every technique, with a link where a source was found.

## Как устроено · How it works

Всё в одном файле `index.html`, без сборки. Приём считает «позу» героя для любого кадра, а плоский рисунок (Canvas 2D) и 3D ([three.js](https://threejs.org), MIT) рисуют одну и ту же позу.

Everything lives in a single `index.html` with no build step. A technique computes the hero's pose for any frame, and both the flat drawing (Canvas 2D) and the 3D view ([three.js](https://threejs.org), MIT) render that same pose.

Запустить у себя · Run locally:

```bash
python3 -m http.server 4173
```

Из сети загружаются three.js и шрифты Google Fonts. Без них плоская часть и настройки продолжают работать.
three.js and Google Fonts load from the network. Without them the flat side and the settings keep working.

## Лицензия · License

[MIT](LICENSE)
