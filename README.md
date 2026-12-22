# Jefatura de Enseñanza · Hospital Tonalá Centro (SESAT)

Sitio institucional de la Jefatura de Enseñanza, publicado con GitHub Pages.

## Publicación en GitHub Pages

1. En la organización **SESAT-Ensenanza**, crear un repositorio público llamado exactamente
   `SESAT-Ensenanza.github.io`.
2. Subir `index.html` y este `README.md` a la raíz del repositorio
   (botón **Add file → Upload files**, rama `main`).
3. Ir a **Settings → Pages**, en *Build and deployment* elegir
   **Deploy from a branch**, rama `main`, carpeta `/ (root)`, y guardar.
4. En uno o dos minutos el sitio queda disponible en:
   `https://sesat-ensenanza.github.io/`

> Si prefiere otro nombre de repositorio (por ejemplo `pagina-ensenanza`), la dirección será
> `https://sesat-ensenanza.github.io/pagina-ensenanza/`.

## Datos pendientes antes de difundir el sitio

Buscar en `index.html` el texto `EDITAR` y los recuadros marcados como **Por confirmar**:

- Horario de atención, correo electrónico y teléfono/extensión de la Jefatura.
- Enlace al portal de verificación de constancias: confirmar que GitHub Pages esté activo
  en el repositorio `constancias` (o trasladar ese portal a esta organización y actualizar el enlace).

## Estructura del repositorio

```
index.html                         Página principal
assets/
  estilos.css                      Diseño compartido por todas las páginas
  config.js                        Enlace para subir evidencias (editar aquí)
educacion-continua/
  cursos-obligatorios.html         Subpágina: cursos obligatorios
  cursos-especializados.html       Subpágina: cursos especializados
cursos/                            Cursos obligatorios (cada uno en su carpeta, archivo index.html)
  induccion/                       CV-OBL-001 · Inducción institucional
  aesp/                            CV-OBL-002 · Acciones Esenciales para la Seguridad del Paciente
  higiene-de-manos/                CV-OBL-003 · Higiene de manos
  notificacion-de-eventos/         CV-OBL-004 · Notificación de eventos
  prevencion-de-infecciones/       CV-OBL-005 · Prevención y control de infecciones
  fuego-y-humo/                    CV-OBL-006 · Fuego y humo
  infraestructura-segura/          CV-OBL-007 · Infraestructura segura y seguridad en el trabajo
  rpbi/                            CV-OBL-008 · Manejo de residuos peligrosos biológico-infecciosos (RPBI)
  uso-seguro-de-medicamentos/      CV-OBL-009 · Uso seguro de medicamentos (simulador)
  farmacovigilancia/               CV-OBL-010 · Farmacovigilancia (simulador)
  prevencion-de-caidas/            CV-OBL-011 · Prevención de caídas
  soporte-vital-basico/            CV-OBL-012 · Soporte vital básico
  sva-acls-basico/                 CV-OBL-013 · Soporte vital avanzado, componente A (simulador ACLS)
  sva-pediatrico-obstetrico/       CV-OBL-013 · Soporte vital avanzado, componente B
  salud-mental/                    CV-OBL-014 · Salud mental y apoyo psicosocial
  hemodialisis-medico/             CV-OBL-015 · Hemodiálisis para el médico de primer contacto
  hemodialisis-enfermeria/         CV-OBL-016 · Hemodiálisis para el personal de enfermería
  atencion-de-urgencias/           CV-OBL-017 · Atención de urgencias
  uso-y-mantenimiento-de-equipo/   CV-OBL-018 · Uso, conservación y mantenimiento del equipo
  plan-de-mejora/                  CV-OBL-019 · Participación en el plan de mejora
```

Todas las páginas usan `assets/estilos.css`; si se omite ese archivo, el sitio se ve sin diseño.

## Enlace para subir evidencias

Los botones **Subir evidencia** de Cursos obligatorios y Cursos especializados toman su enlace de
`assets/config.js`. Mientras esté vacío, el botón muestra "Enlace en configuración".

1. Iniciar sesión en Google con **hospitaltonalacentro5@gmail.com** y crear un formulario en forms.google.com.
2. Agregar preguntas: nombre completo, número de empleado, servicio, curso (lista desplegable) y una
   pregunta de tipo **Subir archivo** (permitir PDF e imágenes).
3. Clic en **Enviar** → ícono de enlace → **Copiar**.
4. En GitHub, abrir `assets/config.js`, clic en el lápiz, pegar el enlace entre las comillas de
   `enlaceEvidencias: ""` y **Commit changes**.

Los archivos quedan en el Google Drive de esa cuenta, en una carpeta con el nombre del formulario,
y las respuestas se pueden ver en una hoja de cálculo.

## Agregar un curso

En `cursos-obligatorios.html` o `cursos-especializados.html` hay una ficha de ejemplo dentro de un
comentario (buscar `PARA AGREGAR UN CURSO`). Copiarla, quitar las marcas de comentario, llenar los
datos y borrar el recuadro "Sin cursos publicados".

- Cursos interactivos en HTML: carpeta `cursos/nombre-del-curso/index.html`.
- Materiales en PDF: carpeta `documentos/`.
- Nombres de archivo en minúsculas, sin acentos, sin ñ y sin espacios (usar guiones).

## Secciones de la página principal

| Sección | Contenido |
|---|---|
| Portada | Identidad institucional y ejes: formación, capacitación, investigación |
| Programas | Internado, servicio social, campo clínico, prácticas profesionales, educación continua (con enlaces a cursos obligatorios y especializados), investigación |
| Congreso | I Congreso de Ciencias de la Salud (CTO2026) y verificación de constancias |
| Servicios en línea | Verificación de constancias (pública); asistencia QR y gestión de alumnos (uso interno) |
| Contacto | Ubicación y medios de contacto |
