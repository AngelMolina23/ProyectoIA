# NutriAR — Reconocimiento de Alimentos con IA Local y Realidad Aumentada Espacial

**NutriAR** es una aplicación móvil para **Android** que integra visión por computadora basada en aprendizaje profundo (**YOLOv8n** adaptado mediante *fine-tuning*) y realidad aumentada espacial (**Unity + AR Foundation + Google ARCore**) para detectar alimentos físicos en tiempo real y anclar paneles informativos nutricionales y modelos 3D en el entorno real.

---

## 1. Integrantes y División de Módulos

| Integrante | Rol / Módulo Asignado | Responsabilidades Principales |
| :--- | :--- | :--- |
| **Angel Yael Molina Díaz** | Módulo de Inteligencia Artificial (`/IA`) | Construcción y curación del dataset (350+ imágenes), *fine-tuning* de YOLOv8n en GPU, evaluación experimental (`Precision`, `Recall`, `mAP@0.5`), análisis de errores y exportación a ONNX (`opset=12`). |
| **Compañero de Equipo** | Módulo de Realidad Aumentada y Unity (`/Unity`) | Configuración de AR Foundation y ARCore en Android, detección de planos, `ARRaycastManager`, gestión de `ARAnchor`, paneles UI, modelos 3D e integración de inferencia local. |

---

## 2. Categorías Reconocidas y Contrato de Integración (IA ↔ Unity)

El modelo fue especializado mediante transferencia de aprendizaje para reconocer **5 categorías de alimentos** manteniendo inferencia 100% local en el dispositivo móvil:

| Índice (`class_id`) | Etiqueta del Modelo (`data.yaml`) | Nombre en Catálogo (`catalogo_alimentos.json`) | Instancias en Dataset | Función Nutricional Principal |
| :---: | :---: | :--- | :---: | :--- |
| `0` | `apple` | Manzana (*Malus domestica*) | 279 | Aporte de fibra soluble (pectina) y regulación digestiva. |
| `1` | `banana` | Plátano (*Musa paradisiaca*) | 81 | Suministro rápido de energía muscular y reposición de potasio. |
| `2` | `broccoli` | Brócoli (*Brassica oleracea*) | 380 | Provisión de micronutrientes antioxidantes y fibra dietética. |
| `3` | `carrot` | Zanahoria (*Daucus carota*) | 100 | Síntesis de vitamina A (retinol) para la salud visual y epitelial. |
| `4` | `orange` | Naranja (*Citrus × sinensis*) | 194 | Fortalecimiento inmunológico y mejora en la absorción de hierro. |

### Especificación Técnica del Modelo Exportado (`best.onnx`)
* **Arquitectura base:** `YOLOv8n` fusionado (73 capas, `3,133,679` parámetros, `8.6 GFLOPs`).
* **Archivos incluidos en `/IA/modelo_exportado/`:** `best.onnx` (`12.2 MB`, FP32, `opset=12` simplificado con `onnxslim`) y `best.pt` (`6.5 MB`).
* **Tensor de entrada:** `(1, 3, 640, 640)` en formato `BCHW` (RGB normalizado `0.0` a `1.0`).
* **Tensor de salida:** `(1, 9, 8400)` donde cada una de las `8,400` columnas contiene `[cx, cy, w, h, p_apple, p_banana, p_broccoli, p_carrot, p_orange]`.
* **Postprocesamiento en dispositivo:** Umbral de confianza configurable (por defecto `0.50`) y *Non-Maximum Suppression* (NMS) con `IoU = 0.45`.

---

## 3. Resultados Experimentales del Módulo de IA

El entrenamiento se ejecutó durante **50 épocas** en Google Colab (GPU NVIDIA Tesla T4, optimizador `AdamW`, `lr0=0.001`, `batch=16`). La evaluación definitiva sobre el **conjunto de prueba independiente (`test`, 52 imágenes y 142 instancias reservadas)** arrojó los siguientes resultados:

| Categoría (Conjunto Test) | Imágenes | Instancias | Precision (P) | Recall (R) | mAP@0.5 | mAP@0.5:0.95 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **GLOBAL (Todas)** | **52** | **142** | **0.8490 (84.9%)** | **0.7736 (77.4%)** | **0.7668 (76.7%)** | **0.5701 (57.0%)** |
| `0: apple` | 7 | 32 | 0.9277 | 0.8028 | 0.7839 | 0.5320 |
| `1: banana` | 9 | 14 | 1.0000 | 0.5714 | 0.5750 | 0.3098 |
| `2: broccoli` | 9 | 42 | 0.6945 | 0.7580 | 0.7348 | 0.5800 |
| `3: carrot` | 15 | 15 | 0.8825 | 0.9333 | 0.9350 | 0.8295 |
| `4: orange` | 15 | 39 | 0.7400 | 0.8028 | 0.8052 | 0.5994 |

* **Comparación frente al modelo base sin *fine-tuning* (`yolov8n.pt` original de MS COCO):** Con un umbral de confianza `>= 0.50` sobre las 52 imágenes de prueba, el modelo original solo detectó **38 de 138 cajas estándar (27.5%)**, mientras que nuestro modelo con *fine-tuning* detectó **134 objetos (97.1%, un incremento de +252.6%)**.

---

## 4.Estructura del Repositorio

```text
NutriAR/
├── IA/
│   ├── dataset/                 # Configuración data.yaml y particiones train, valid y test
│   ├── entrenamiento/           # Notebook Jupyter/Colab con el entrenamiento y evaluación
│   ├── modelo_exportado/        # Pesos adaptados best.onnx (12.2 MB) y best.pt (6.5 MB)
│   └── evaluacion/              # Curvas de entrenamiento, matriz de confusión y predicciones
├── Unity/
│   └── Assets/                  # Escenas ARCore, scripts C#, modelos 3D, prefabs y catalogo_alimentos.json
├── Documentacion/               # Diagramas de arquitectura, bitácora de pruebas y reporte PDF
└── README.md