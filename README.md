# Galería de cartas de producción musical

Galería web con 10 cartas de estilo Pokémon, donde cada carta representa una marca o programa muy conocido del mundo de la producción musical: Waves, Soundtoys, Ableton, FL Studio, FabFilter, iZotope, Valhalla DSP, Arturia, Native Instruments y Pro Tools.

Cada carta tiene un tipo (**EFECTOS**, **DAW** o **INSTRUMENTOS**), un color propio, el logotipo de la marca y una descripción corta. La galería permite ver todas las cartas en la página principal y abrir cada una a tamaño completo en su propia página de detalle.

## Las cartas

| Carta | Tipo | Descripción |
|---|---|---|
| Waves | Efectos | Plugins de mezcla y mastering de alta calidad. |
| Soundtoys | Efectos | Efectos creativos con un sonido único. |
| Ableton | DAW | Una de las DAWs más potentes y flexibles. |
| FL Studio | DAW | Crea música fácilmente con un flujo intuitivo. |
| FabFilter | Efectos | Filtros y procesadores de máxima precisión. |
| iZotope | Efectos | Herramientas de procesamiento de audio con IA avanzada. |
| Valhalla DSP | Efectos | Reverb y delay de máxima calidad. |
| Arturia | Instrumentos | Instrumentos y efectos para dar vida a tus ideas. |
| Native Instruments | Instrumentos | Librerías y herramientas para producir sin límites. |
| Pro Tools | DAW | La estación de trabajo más usada en la industria para editar y mezclar audio. |

## Estructura del proyecto

```
nom-alumne-galeria/
├── index.html              # Galería principal
├── com-ho-hem-fet.html     # Página de tecnologías (cómo se ha hecho)
├── referencias.html        # Página de fuentes
├── styles.css              # Estilos principales
├── README.md               # Este archivo
├── img/
│   ├── thumbnails/         # Miniaturas (opcional)
│   │   ├── waves-thumb.jpg
│   │   └── ...
└── detalls/                # Páginas de detalle
    ├── waves.html
    └── ...
```

## Cómo se ha hecho

### Diseño de las imágenes

Las 12 cartas se han diseñado con **ChatGPT**, pidiéndole imágenes con estética de cartas Pokémon: marco dorado, etiqueta "Básico", un símbolo de tipo en la esquina, un fondo de color distinto para cada marca y una descripción en la parte inferior. Después se han guardado en `img/fullsize/` (tamaño completo) y, si hacía falta, en `img/thumbnails/` (miniaturas).

### Los logotipos

Los logotipos de las marcas se han buscado en internet, en enlaces gratuitos, y se han colocado pequeños en el centro de cada carta, siguiendo el ejemplo de Bohdan. Las marcas y sus logotipos pertenecen a sus respectivos propietarios y se usan solo con fines educativos. Las fuentes están recogidas en `referencias.html`.

### Tecnologías utilizadas

- **HTML**: estructura de todas las páginas (galería, detalle, cómo se ha hecho y referencias).
- **CSS** (`styles.css`): diseño de la galería en cuadrícula, colores, sombras y efectos al pasar el ratón.
- **`object-fit`**: propiedad CSS que se ha utilizado para encuadrar las cartas dentro de su contenedor sin deformarlas, manteniendo siempre su proporción (`contain` para ver la carta entera y `cover` para rellenar el espacio). Es una técnica que también se le explicó a un compañero, Raúl.
- **GitHub Copilot**: asistente de código utilizado para generar el HTML y el CSS y para encuadrar las imágenes.
- **ChatGPT**: herramienta de IA utilizada para diseñar las imágenes de las cartas.
- **Claude**: asistente de IA utilizado para explicar conceptos como `object-fit` y para preparar las instrucciones que se le dieron a GitHub Copilot.

### Requisitos de la web

Todo lo demás se ha hecho siguiendo lo que pide el enunciado de la web: una galería principal, una página de detalle por cada imagen, una página con las tecnologías utilizadas, una página de fuentes y la estructura de carpetas indicada.

## Cómo ver la web

1. Descarga o clona el repositorio.
2. Abre `index.html` en tu navegador.
3. Haz clic en cualquier carta para ver su página de detalle a tamaño completo.

No hace falta instalar nada ni usar un servidor.

## Páginas

- **`index.html`**: galería principal con las 12 cartas.
- **`detalls/<nombre>.html`**: página de detalle de cada carta, con la imagen a tamaño completo, su tipo y un enlace para volver a la galería.
- **`com-ho-hem-fet.html`**: explicación de las herramientas y tecnologías utilizadas.
- **`referencias.html`**: fuentes de los logotipos, documentación consultada y herramientas de ayuda.

## Créditos y aviso legal

- Imágenes de las cartas: generadas con ChatGPT.
- Logotipos: propiedad de Waves, Soundtoys, Ableton, Image-Line, FabFilter, iZotope, Valhalla DSP, Arturia, Native Instruments y Avid. Usados únicamente con fines educativos, sin ánimo de lucro.
- Estilo de las cartas: inspirado en las cartas Pokémon. Pokémon y sus elementos son propiedad de sus respectivos dueños. Este proyecto no está afiliado a ellos.

## Autor

Proyecto realizado por Isaias Tiburcio. como trabajo de clase.
