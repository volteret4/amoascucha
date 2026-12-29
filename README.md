# Amoascuchá

Un blog de opiniones personales sobre discos, hecho con [Hugo](https://gohugo.io/).

**[Instalación](#instalación-individual)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/amoascucha/)

## Para qué sirve

Para guardar y compartir lo que opino de cada disco que escucho.

[Versión pública](https://volteret4.github.io/amoascucha/).

## Instalación individual

Necesitas Hugo en su edición extendida. Los temas son submódulos.

```bash
git clone --recurse-submodules https://github.com/volteret4/amoascucha.git
```

```bash
cd amoascucha && hugo server
```

Se abre en <http://localhost:1313>. Al subir a `main`, GitHub Actions publica la web.

## Uso

**Versión pública:** <https://volteret4.github.io/amoascucha/>.

Cada disco es un Markdown en `content/`. Escribe uno nuevo, compruébalo con `hugo server` y súbelo a `main`: la web se publica sola.

## tumtumpa

Este proyecto se enlaza desde el índice de [tumtumpa](https://volteret4.github.io/tumtumpa-web/), pero no se instala con él. Para los módulos que sí se instalan juntos, [mira su instalación](https://github.com/volteret4/tumtumpa-web#instalación).

Tumtumpa Discover, que sí se instala con tumtumpa, está en [escuchowsky](https://github.com/volteret4/escuchowsky).
