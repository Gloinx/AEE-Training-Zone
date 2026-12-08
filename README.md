# Simulacros Acción Educativa en el Exterior

Entrenamiento tipo test con las preguntas oficiales de convocatorias anteriores (docentes y asesores técnicos).

## Archivos
- `index.html`: la aplicación (simulacro, práctica por norma, falladas, progreso).
- `bank.json`: el banco de preguntas con su respuesta oficial. Cada pregunta es un bloque con id, convocatoria, enunciado, opciones, respuesta, norma y bloque.

## Publicar en GitHub Pages (sin instalar nada)
1. En github.com, pulsa **New repository**, nómbralo (por ejemplo `simulacros`), déjalo en **Public** y créalo.
2. En el repositorio: **Add file → Upload files**, arrastra `index.html`, `bank.json` y este `README.md`, y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y guarda.
4. Espera un par de minutos. La web quedará en `https://TU-USUARIO.github.io/simulacros/`.

## Actualizar
- Para cambiar algo, abre el archivo en GitHub (icono del lápiz), edítalo o súbelo de nuevo con **Add file → Upload files** (sustituye al anterior) y confirma. La web se republica sola en 1-2 minutos.
- Las preguntas nuevas se añaden como bloques al final de `bank.json`, con el mismo formato que las existentes.

## Tu progreso
El progreso se guarda en el navegador de cada dirección web. Al pasar a esta web, exporta la copia de seguridad desde la pestaña **Progreso** del artefacto antiguo e impórtala aquí.

## Privacidad
Con un repositorio público, cualquiera puede ver el código y el banco de preguntas. GitHub Pages en repositorios privados requiere un plan de pago; Cloudflare Pages y Netlify lo permiten gratis.
