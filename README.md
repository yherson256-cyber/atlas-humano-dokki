# Atlas Anatómico y Fisiológico Interactivo (Tortora & Derrickson)

Aplicación web integral, interactiva y educativa diseñada a partir de los **11 Sistemas del Cuerpo Humano**, sus componentes anatómicos específicos, capas histológicas, fisiología y circuitos de retroalimentación homeostática descritos en la obra de referencia **"Principios de Anatomía y Fisiología"** de *Gerard J. Tortora y Bryan Derrickson*.

---

## 🚀 Cómo Ejecutar la Aplicación

### Opción 1: Uso Inmediato (Sin dependencias ni Node.js requerido)
Simplemente haz **doble clic** o abre el archivo en cualquier navegador moderno (Edge, Chrome, Opera GX, Brave, Firefox):
```text
e:\atlas-humano-tortora\index.html
```
No requiere compilación ni instalación previa; funciona de forma local y autónoma con diseño responsivo, capas SVG interactivas, fichas técnicas y simuladores.

---

### Opción 2: Modo Desarrollo con Vite y Node.js (Opcional)
Si deseas trabajar con el entorno React/TypeScript completo:
1. Instala [Node.js](https://nodejs.org) si aún no lo tienes (o vía PowerShell: `winget install OpenJS.NodeJS`).
2. Abre la terminal en esta carpeta:
   ```bash
   cd e:\atlas-humano-tortora
   npm install
   npm run dev
   ```

---

## 📁 Estructura del Proyecto

```text
e:\atlas-humano-tortora\
├── index.html                  # Aplicación web interactiva completa
├── package.json                # Configuración de dependencias (React, Vite, TypeScript)
├── README.md                   # Documentación técnica y guía de estudio
└── src/
    ├── types/
    │   └── anatomy.ts          # Definiciones de tipos e interfaces de TypeScript
    └── data/
        ├── systemsData.js      # Dataset taxonómico completo de los 11 sistemas corporales
        ├── homeostasisLoops.js # Bucles de retroalimentación (PA, calcemia, glucemia, etc.)
        └── quizQuestions.js    # Banco de preguntas clínicas de opción múltiple y flashcards
```

---

## 🌟 Características Principales

1. **Visor Anatómico Multicapa 2D/SVG**:
   - Silueta corporal con selector dinámico de capas (Esqueleto, Cardiovascular, Nervioso, Respiratorio, Digestivo, Urinario).
   - Hotspots interactivos con animación pulsante que abren la ficha detallada de cada órgano.
2. **Explorador de los 11 Sistemas de Tortora**:
   - Cada sistema posee su tarjeta descriptiva, funciones globales, código de color y desglose de órganos.
3. **Ficha Técnica Profunda (Deep Dive)**:
   - **🔬 Histología y Células**: Células especializadas (podocitos, neumocitos tipo II, células beta, osteoclastos, células parietales, etc.) con sus funciones microscópicas.
   - **⚡ Fisiología Tortora**: Funciones y mecanismos paso a paso.
   - **⚖️ Homeostasis**: Contribución de cada estructura al equilibrio del medio interno.
   - **🩺 Correlaciones Clínicas**: Principales patologías y desequilibrios.
4. **Simulador de Bucles Homeostáticos**:
   - Visualización interactiva en 5 etapas (*Estímulo ➔ Receptor ➔ Centro Integrador ➔ Efector ➔ Respuesta*) de los bucles de retroalimentación negativa y positiva.
5. **Módulo de Estudio y Quiz**:
   - Preguntas de opción múltiple con explicación justificada y referencia por capítulos de Tortora.
   - Tarjetas de memoria (Flashcards 3D) interactivas con giro de tarjeta.

