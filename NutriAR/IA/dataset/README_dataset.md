# Documentación del Conjunto de Datos (Dataset) — NutriAR

Este documento describe la estructura, procedencia y metodología de anotación del conjunto de datos utilizado para entrenar el modelo de detección de objetos del proyecto **NutriAR**.

---

## 1. Definición de Categorías y Clases
El modelo se especializa exactamente en **cinco categorías** de alimentos y hortalizas, asignadas con índices fijos (0 a 4) para asegurar la compatibilidad con el contrato de integración con Unity:

| Índice (`class_id`) | Etiqueta YOLO / Roboflow | Nombre Común (UI) | Instancias Anotadas |
| :---: | :---: | :--- | :---: |
| `0` | `apple` | Manzana (*Malus domestica*) | 279 |
| `1` | `banana` | Plátano (*Musa paradisiaca*) | 81 |
| `2` | `broccoli` | Brócoli (*Brassica oleracea*) | 380 |
| `3` | `carrot` | Zanahoria (*Daucus carota*) | 100 |
| `4` | `orange` | Naranja (*Citrus × sinensis*) | 194 |

* **Total de instancias etiquetadas (Bounding Boxes):** 1,034 cajas delimitadoras validadas.

---

## 2. Procedencia y Recopilación de Imágenes
* **Fuente principal:** Repositorios abiertos y curados de *Roboflow Universe* (bajo licencias de acceso público y abiertos para investigación educativa).
* **Variabilidad incluida:** Se seleccionaron imágenes con variaciones de iluminación (luz natural y artificial), diferentes ángulos cenitales y frontales, fondos variados (mesas de madera, escritorios y manteles) y escenas con múltiples objetos para garantizar la capacidad de detección simultánea.

---

## 3. Partición del Dataset (Train / Valid / Test)
Para evitar la fuga de datos (*data leakage*) y cumplir con los requerimientos experimentales, el conjunto de datos se dividió en tres particiones estrictamente independientes:
1. **Conjunto de Entrenamiento (`train`):** Utilizado para el ajuste de pesos de la red neuronal durante el *fine-tuning*.
2. **Conjunto de Validación (`valid`):** Utilizado para evaluar el rendimiento durante las 50 épocas y seleccionar el mejor modelo (`best.pt`). Consta de **103 imágenes** y 312 instancias.
3. **Conjunto de Prueba Independiente (`test`):** Reservado estrictamente para la evaluación final (nunca visto por el modelo durante el entrenamiento). Consta de **52 imágenes independientes** (superando el mínimo de 50 requerido) y 142 instancias anotadas.

---

## 4. Preprocesamiento y Anotación
* **Formato de anotación:** Cuadros delimitadores (*bounding boxes*) en formato YOLOv8 (`.txt`).
* **Preprocesamiento aplicado:**
  * *Auto-Orient:* Corrección automática de la orientación EXIF de las fotografías móviles.
  * *Resize:* Redimensionamiento estandarizado a **640x640 píxeles** (con estiramiento de relación de aspecto) para empatar con la entrada nativa del modelo YOLOv8n.