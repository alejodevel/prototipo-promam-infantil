# Promam Infantil — Prototipo (v2)

Prototipo estático (HTML/CSS puro, sin build) para revisión con la clienta y para publicar en GitHub Pages.

## Estructura
```
index.html                       Home
nosotros.html
servicios.html                   Hub de servicios (7 programas, con foto)
estimulacion-temprana.html
kinesiologia-infantil.html
fonoaudiologia-infantil.html
movimiento-para-aprender.html
condicion-espectro-autista.html
red-promam-educa.html
terapia-ocupacional.html         Placeholder — falta el documento de contenido
contacto.html                    Formulario + cards de contacto (simplificada)
assets/css/style.css             Sistema de diseño (paleta, tipografía, componentes)
assets/fonts/                    Lora + Manrope (woff2, self-hosted)
assets/img/                      Logo e ícono de marca
assets/img/photos/               ← AQUÍ VAN TUS FOTOS (ver lista abajo)
```

## Fotos: nombres exactos que debes usar
El sitio ya está cableado para leer las fotos desde `assets/img/photos/`. Mientras el archivo
no exista, se muestra automáticamente un fondo degradé de marca con el nombre del archivo
esperado — apenas agregues la foto con el nombre correcto, reemplaza el placeholder sola,
sin tocar el HTML.

Guarda cada foto en `assets/img/photos/` con **exactamente** este nombre (jpg):

| Archivo | Dónde se usa |
|---|---|
| `hero-home.jpg` | Hero del Home |
| `hero-nosotros.jpg` | Hero de Nosotros |
| `equipo-nosotros.jpg` | Foto secundaria dentro de Nosotros (equipo) |
| `hero-servicios.jpg` | Hero de Servicios |
| `hero-estimulacion-temprana.jpg` | Hero y card de Estimulación Temprana (se reutiliza en Home y Servicios) |
| `hero-kinesiologia-infantil.jpg` | Hero y card de Kinesiología Infantil |
| `hero-terapia-ocupacional.jpg` | Hero y card de Terapia Ocupacional |
| `hero-fonoaudiologia-infantil.jpg` | Hero y card de Fonoaudiología Infantil |
| `hero-movimiento-para-aprender.jpg` | Hero y card de Movimiento para Aprender® |
| `hero-condicion-espectro-autista.jpg` | Hero y card de Condición del Espectro Autista |
| `hero-red-promam-educa.jpg` | Hero y card de Red PROMAM Educa® |

Son 11 fotos en total. Cada hero se reutiliza automáticamente como imagen de card en Home y en
Servicios — no hace falta subir la foto dos veces ni con nombres distintos.

Formato recomendado: horizontal, mínimo 1200×900px, buena luz natural, foco en la interacción
niño-terapeuta o niño-familia (según el tono ya definido en la propuesta de identidad visual).

## Publicar en GitHub Pages
1. Crear un repo nuevo y subir todo el contenido de esta carpeta a la raíz del repo (no dentro
   de una subcarpeta), o a una carpeta `/docs`.
2. En GitHub: Settings → Pages → Source → seleccionar la rama y carpeta (`/root` o `/docs`).
3. La URL queda tipo `https://<usuario>.github.io/<repo>/`.

No requiere build ni dependencias — es HTML/CSS estático, así que funciona igual localmente
abriendo `index.html` en el navegador.

## Qué cambió en esta versión
- Contenedor más ancho (1320px) y layout menos centrado/apretado en desktop.
- Iconografía propia rediseñada: chips de color (turquesa/mostaza/coral/azul) con íconos de
  trazo redondeado, más amigable y menos genérica.
- Todas las secciones ahora usan fondos alternados (blanco/arena/turquesa muy suave) para que
  nunca queden dos secciones blancas seguidas sin separación.
- Sección "Nuestros programas" del Home ahora usa las mismas cards con foto que Servicios
  (resumidas), en vez de íconos sueltos — y sumé una bajada de texto bajo el título para SEO.
- Botones reales en todos lados ("Conocer programa", etc.) — nada de texto con flecha.
- Bloque de Reembolso ahora es una card contenida con sombra (como en promam.cl), e incluye el
  botón "Pagar con Transbank / WebPay" que faltaba.
- Beneficios rediseñados como cards con ícono en vez de líneas sobre el texto.
- WhatsApp, Instagram y Facebook con íconos reales (no placeholders de texto) en el footer.
- Botón flotante de WhatsApp en todas las páginas.
- Navbar: botón "Agenda una evaluación" con padding correcto; hero y ticker ya no se pisan.
- Menú mobile: ahora cubre toda la pantalla, tiene botón de cierre (X) con buen contraste, y el
  submenú de Servicios es visible dentro del panel.
- Página de Contacto simplificada: formulario + cards de contacto + footer, sin el CTA
  redundante que llevaba a la misma página.
- Sistema de fotos por nombre de archivo (ver tabla arriba) con placeholder automático mientras
  no exista el archivo.

## Pendiente
- **Terapia Ocupacional**: falta el documento de contenido. La página ya tiene la estructura
  lista, solo falta el texto.
- **Fotos reales**: ver tabla de nombres de archivo arriba.
- **Formulario de contacto**: por ahora es solo visual (sin backend/envío real). Cuando pasemos
  a desarrollo, hay que conectarlo a un servicio de envío (Formspree, backend propio, etc.).
- **Logo**: se usó el logo entregado por la clienta recortado directamente de las imágenes de
  referencia (no vectorizado). Reemplazar por la versión vectorizada final cuando esté lista,
  manteniendo el mismo nombre de archivo (`assets/img/logo_horizontal.png`,
  `assets/img/icon_only.png`) para que no haya que tocar el HTML.

## Datos reutilizados de promam.cl (confirmado por Alejandro)
- Teléfono, WhatsApp, correo y horario de atención.
- Listado de isapres.
- Listado de comunas de cobertura.
