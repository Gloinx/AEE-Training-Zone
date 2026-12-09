# Simulacros Acción Educativa en el Exterior

Entrenamiento tipo test con las preguntas oficiales de convocatorias anteriores (docentes y asesores técnicos), más estadísticas, resumen de convocatorias y normativa.

## Archivos
- `index.html`: la aplicación (simulacro, práctica por norma, falladas, progreso, convocatorias, estadísticas, normativa).
- `bank.json`: banco de preguntas con su respuesta oficial.
- `stats.json`: datos de la sección Estadísticas (peso de cada norma por convocatoria, artículos y preguntas repetidas).
- `info.json`: textos de la sección Convocatorias (plazas, plazos, fases, comparativa) y lista de la sección Normativa.
- `normativa/`: carpeta para PDF de normativa que quieras tener dentro de la web.

## Publicar en GitHub Pages (sin instalar nada)
1. En github.com, pulsa **New repository**, nómbralo (por ejemplo `simulacros`), déjalo en **Public** y créalo.
2. **Add file → Upload files**: arrastra el contenido de esta carpeta (los cuatro archivos y la carpeta `normativa`) y pulsa **Commit changes**.
3. **Settings → Pages**: *Deploy from a branch*, rama **main**, carpeta **/ (root)**. Guarda.
4. En un par de minutos la web estará en `https://TU-USUARIO.github.io/simulacros/`.

## Actualizar
- Edita o vuelve a subir un archivo desde GitHub (icono del lápiz o **Add file → Upload files**) y la web se republica sola.
- Nuevas preguntas: añade bloques al final de `bank.json` con el mismo formato.
- Nueva convocatoria: edita `info.json` (sección `conv`, `comparativa`, `perspectiva`).

## Añadir normativa en PDF a la web
1. Sube el PDF a la carpeta `normativa/` (por ejemplo `normativa/rd-1027-1993.pdf`).
2. En `info.json`, dentro de `normativa`, busca la norma y cambia `"pdf": null` por `"pdf": "normativa/rd-1027-1993.pdf"`. Aparecerá el botón «PDF guardado en la web».
También puedes subir documentos solo para tu dispositivo desde la propia sección Normativa («Mis documentos en este dispositivo»).

## Tu progreso
Se guarda en el navegador de cada dirección web. Al cambiar de dirección, exporta la copia de seguridad desde la pestaña **Progreso** del sitio antiguo e impórtala en el nuevo.

## Privacidad
Con repositorio público, cualquiera puede ver el código y los datos. GitHub Pages en repositorios privados requiere plan de pago; Cloudflare Pages y Netlify lo permiten gratis.

## Puestos y plazas (Estadísticas)
Los datos están en `puestos.json`. Se generan a partir de los anexos del BOE (resoluciones de cada concurso).
Para añadir un año o corregir datos, pide que se regenere el archivo y sustituye `puestos.json` en el repositorio.

## Resumen para candidatos (Convocatorias)
Fechas, cómo solicitar, requisitos, pruebas, vacantes por tipo y destino, y un checklist interactivo del baremo (se guarda en el navegador). Datos en `info.json` (`resumen2`).

## Actualización con los PDF oficiales 2026-27
Las convocatorias de docentes (BOE-A-2026-22807) y asesorías (BOE-A-2026-22806) se han leído íntegras: Anexo I de plazas (134 docentes y 19 asesorías), idiomas, Anexos III y IV y baremo. `puestos.json` (`oferta`, `ofertaA`) y `info.json` (`resumen2`) salen de ahí.

## Oficinas y centros, acceso y novedades automáticas
- **Oficinas** (`oficinas.json`): directorio por país con enlace a la web oficial. Las webs propias de cada país se completan solas al ejecutarse la actualización.
- **Novedades** (`novedades.json`): las rellena `scripts/actualizar_oficinas.py`, lanzado cada día por `.github/workflows/actualizar-oficinas.yml` (también a mano desde Actions > "Actualizar oficinas y novedades AEE" > Run workflow).
- **Fotos**: copia tus imágenes en `img/` y descríbelas en `fotos.json`, por ejemplo `{"fotos":[{"src":"img/rabat.jpg","alt":"Consejería en Rabat","pie":"Rabat"}]}`. Aparecen en la portada.
- **Acceso**: perfil local guardado en el navegador (sin contraseña ni servidor).
