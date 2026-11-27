# Práctica 5 · Biometría: detección y caracterización de caras

Dos prototipos interactivos de visión por computador que **reaccionan en tiempo real** a la información extraída del rostro a través de la webcam. Todo el proyecto está en un único notebook: [`VC_P5_tarea_final.ipynb`](VC_P5_tarea_final.ipynb).

| | Prototipo A: **StyleMirror** | Prototipo B: **FaceFX Dragon** |
|---|---|---|
| Idea | Probador de disfraces virtuales que se coloca solo sobre la cara | Filtro para videollamadas controlado solo con gestos faciales |
| Detección | MTCNN (caja + 5 keypoints) | MediaPipe FaceLandmarker (478 landmarks + blendshapes) |
| Modelo | **CNN propia** entrenada sobre `DatabaseGender59x65` | Sin entrenamiento (modelo preentrenado de MediaPipe) |
| Reacción | Sombrero de copa + bigote, o corona de flores + destellos, según la clase predicha. Si el modelo no está seguro, muestra un "?" | Fuego al abrir la boca, corazones al hacer un "besito", gafas que brillan al parpadear |

---

## Demos

<table>
  <tr>
    <td align="center"><b>Prototipo A · StyleMirror</b></td>
    <td align="center"><b>Prototipo B · FaceFX Dragon</b></td>
  </tr>
  <tr>
    <td><img src="output/protoA_stylemirror.gif" alt="Demo de StyleMirror" width="360"></td>
    <td><img src="output/protoB_facefx_dragon.gif" alt="Demo de FaceFX Dragon" width="360"></td>
  </tr>
</table>

Los vídeos `.gif` de cada prototipo están en la carpeta [`output/`](output/).

---

## Resultados

Evaluación sobre el conjunto de test (178 imágenes, no usado en entrenamiento ni en selección de hiperparámetros):

| Modelo | Accuracy | F1 macro | Entrenamiento | Inferencia (ms/img) | Tamaño |
|---|---|---|---|---|---|
| HOG + SVM | **0.882** | **0.882** | 1.4 s | 1.9 | 14.7 MB (+HOG) |
| CNN propia | 0.820 | 0.820 | 2.4 min (49 épocas, CPU) | 8.1 | 0.08 M params |
| DeepFace.analyze* | 0.775 | 0.761 | — (preentrenado) | 453.6 | modelo externo |

\* Evaluado sobre el test completo (178 imágenes). `DeepFace` clasifica casi todo como `Male` (recall 1.00 en `Male` frente a 0.54 en `Female`), lo que indica que el recorte 59×65 en escala de grises le queda lejos de su dominio de entrenamiento.

---

## Cómo funciona el Prototipo A

1. **Espejo y detección:** se voltea el fotograma y se detecta la cara con MTCNN sobre una versión reducida, cada 3 fotogramas.
2. **Alineación a la geometría del dataset:** con los keypoints de los ojos se aplica una transformación de similitud (ojos horizontales, distancia y posición fijas) y se reproduce el recorte elíptico con fondo gris, para acercar la cara de la webcam a la distribución de entrenamiento (59×65, gris).
3. **Clasificación:** la CNN predice, las probabilidades se suavizan con una media móvil exponencial y se exige una confianza mínima (`min_conf=0.70`). Por debajo, no se decide: se muestra "?" y no se pone disfraz.
4. **Reacción:** los accesorios se dibujan anclados a ojos, nariz y boca, y rotan con la inclinación de la cabeza.

## Cómo funciona el Prototipo B

| Gesto | Señal | Reacción |
|---|---|---|
| Abrir la boca | blendshape `jawOpen` | Aliento de fuego (partículas aditivas en la dirección "hacia abajo" de la cara) |
| Besito | blendshape `mouthPucker` | Corazones que suben desde la boca |
| Parpadear | `eyeBlinkLeft` / `eyeBlinkRight` | Las lentes de las gafas brillan y se cuenta el parpadeo |
| Inclinar la cabeza | ángulo entre los ojos | Gafas y fuego rotan con la cabeza |

---

### Controles de las demos

| Tecla | Acción |
|---|---|
| `q` / `Esc` | Salir |
| `r` | Iniciar / detener grabación (máx. 30 s, guarda `.mp4` y `.gif` en `output/`) |
| `s` | *(solo StyleMirror)* Intercambiar qué disfraz corresponde a cada clase |

---

## Dataset

- **DatabaseGender59x65:** 1184 caras recortadas de 59×65 px (582 `Female`, 602 `Male`) con máscara elíptica sobre fondo gris. Se cargan en escala de grises (1 canal).
- Se ignoran ficheros que no son imágenes (`Thumbs.db`).
- Partición estratificada **70 % train / 15 % val / 15 % test** (828 / 178 / 178).
- Dataset pequeño → CNN compacta con regularización fuerte (BatchNorm, Dropout) y aumento de datos (volteo, rotación, zoom, traslación, contraste) activo solo en entrenamiento, con relleno de bordes con el gris del fondo.
- Entrenamiento con `EarlyStopping`, `ReduceLROnPlateau` y `ModelCheckpoint`.

## Limitaciones y consideraciones éticas

- **Clasificación de apariencia, no de identidad.** El modelo predice la etiqueta binaria del dataset a partir de la apariencia facial; no infiere ni refleja el género de ninguna persona, y excluye a quienes no encajan en las dos categorías. Por eso se plantea como **juego/demostración educativa**, nunca como sistema que tome decisiones sobre personas.
- **Sesgos:** estos clasificadores suelen rendir peor según tono de piel, edad, peinado, vello facial o gafas. El dataset es pequeño y de composición desconocida.
- **Cambio de dominio:** la webcam (color, otra iluminación y encuadre) difiere del dataset. La alineación a la geometría del dataset lo mitiga, pero sigue siendo la principal fuente de errores en vivo (se puede ver en la ventana `aligned`).
