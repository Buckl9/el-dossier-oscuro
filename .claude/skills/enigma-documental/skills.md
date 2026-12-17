---
name: enigma-documental
description: Produce documentales de misterio estilo Detrás del Enigma, Más Allá de la Realidad y Dorcky combinando clips reales (Pixabay/locales), recreaciones IA (Higgsfield) y estética de archivo clasificado en Remotion.
---

# Reglas de Producción: El Dossier Oscuro (Documental & Archivo Clasificado)

## 1. Preparación de Audio
- Si existen archivos divididos en la carpeta del episodio (`parte1.mp3`, `parte2.mp3`, etc.), únelos automáticamente en orden usando `ffmpeg` en un único archivo `voz.mp3`.
- Analiza `voz.mp3` con Whisper (instálalo si no está) para extraer los tiempos exactos de cada frase y sincronizar las escenas.

## 2. Estrategia Visual Híbrida (Clips Reales + Higgsfield + Archivos)
- **Clips locales prioritarios:** Si existe una subcarpeta `clips/` dentro del episodio, úsalos en las escenas correspondientes recodificándolos a 1080p/30fps con `ffmpeg`.
- **40% Clips Reales de Atmósfera (Pixabay API):** Si existe `PIXABAY_API_KEY`, busca en inglés mediante la API de videos de Pixabay (`https://pixabay.com`) y descarga clips horizontales 1080p reales (pasillos oscuros, relojes analógicos, laboratorios, lluvia, bosques, archivos) para intercalar movimiento real y ahorrar créditos de Higgsfield. Recórtalos a 6-8 segundos con `ffmpeg`.
- **45% Recreaciones Cinematográficas (Higgsfield):** Genera imágenes fijas 16:9 usando los créditos de Higgsfield para las escenas históricas, cámaras subterráneas, experimentos y momentos clave descritos en `guion.txt`. Agrega SIEMPRE al final del prompt: `"cinematic dark documentary style, 35mm film grain, dramatic chiaroscuro lighting, deep shadows with subtle amber and cyan accents, photorealistic, 8k, no text"`.
- **15% Gráficos y Datos Animados (Remotion):** Para cada etiqueta `[DATO EN PANTALLA: ...]`, muestra una tarjeta minimalista oscura en la esquina inferior izquierda con tipografía limpia y borde dorado envejecido (`#F59E0B`).

## 3. Estética de Edición en Remotion (1920x1080, 30fps)
- Cambia de plano cada 6 a 9 segundos para mantener la retención alta.
- **Movimiento continuo:** Aplica un zoom lento (`scale` 1.0 a 1.07) o paneo suave a todas las imágenes fijas de Higgsfield.
- **Estética de Archivo Secreto (Toque Dorcky / Dossier):**
  - Aplica un filtro sutil de cinta analógica / grano de película de 35mm y viñeta oscura en los bordes para unificar los clips reales con las imágenes de Higgsfield.
  - Muestra etiquetas de clasificación estilo expediente militar en la esquina superior derecha (ej. `"EXPEDIENTE #01 — CLASIFICADO"` o `"GRADO DE EVIDENCIA: INCONCLUSO"`) con tipografía monoespaciada (tipo máquina de escribir) y detalles en rojo oscuro (`#DC2626`) o dorado envejecido (`#F59E0B`).
  - En los cambios de capítulo (ej. `[01:45 - 04:00]`), muestra una pantalla negra rápida de 1.5 segundos con efecto de texto escribiéndose a máquina y un sonido sutil de tecla o impacto grave.

## 4. Diseño Sonoro
- Si existe `assets/musica.mp3`, ponla de fondo al 10% de volumen con fade-in y fade-out suaves.
- Si existen efectos en `assets/sfx/` (`whoosh.mp3`, `impact.mp3`, `tecla.mp3`), úsalos al 20% en cambios de capítulo y aparición de expedientes.

## 5. Entrega Ligera para Android
- Renderiza primero `preview.mp4` en 640x360 para revisión rápida en el celular.
- Tras aprobación del usuario, renderiza `final.mp4` en 1920x1080 comprimido con `ffmpeg` (`-crf 23`).
