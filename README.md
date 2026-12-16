# Presentación ANE2

Diapositivas en Beamer (16:9): *Desarrollo y despliegue de un sistema autónomo y de bajo costo para el monitoreo del espectro basado en SDR*.

Autor: GCPDS (Universidad Nacional de Colombia).

## Estructura

```
presentacion.tex    # preámbulo, datos de portada, secciones y orden de diapositivas
diapositivas/Dn.tex # una diapositiva (un frame) por archivo
imagenes/           # figuras
referencias.bib     # bibliografía (vacía, aún no conectada al preámbulo)
presentacion.pdf    # salida compilada, se versiona
```

## Compilar

Requiere una distribución TeX con `latexmk`, Beamer, TikZ y `babel` en español.

```bash
latexmk -pdf presentacion.tex   # compilar
latexmk -c                      # borrar auxiliares y conservar el PDF
```

## Diapositivas

| Archivo | Sección | Contenido |
|---------|---------|-----------|
| D15 | Demostración en vivo | Parte Experimental |
| D3 | Fundamentos | Diagrama general |
| D11 | Fundamentos | Antenas del nodo sensor |
| D5 | Fundamentos | Procesamiento del nodo |
| D4 | Fundamentos | Nodo sensor |
| D14 | Fundamentos | Plataforma web |
| D6 | Fundamentos | Campañas de medición |
| D13 | Fundamentos | Despliegue del sistema |
| D12 | Metodología | Red de nodos sensores en la plataforma |

## Presentación de la plataforma

`Presentación-Plataforma/plataforma.tex` es una presentación aparte sobre la plataforma web (introducción, nivel de usuario y funcionamiento interno). Usa sus propias diapositivas en `Presentación-Plataforma/diapositivas/` y las figuras de `imagenes/`. Contexto: `contexto/plataforma.md`.

```bash
cd Presentación-Plataforma && latexmk -pdf plataforma.tex
```

| Archivo | Sección | Contenido |
|---------|---------|-----------|
| D1 | — | Portada |
| D2 | Introducción | Qué es la plataforma |
| D3 | Introducción | Del dato al reporte |
| D4 | Nivel de usuario | Ingreso y autenticación |
| D5 | Nivel de usuario | Perfiles y control de acceso |
| D6 | Nivel de usuario | Navegación de la interfaz |
| D7 | Nivel de usuario | Servicios |
| D8 | Nivel de usuario | Monitoreo en vivo |
| D9 | Nivel de usuario | Campañas de medición |
| D10 | Nivel de usuario | Reporte de cumplimiento |
| D11 | Funcionamiento interno | Arquitectura y tecnologías |
| D12 | Funcionamiento interno | Comunicación en tiempo real |
| D13 | Funcionamiento interno | Base de datos |
| D14 | Funcionamiento interno | Ciclo de vida de un dato |
| D15 | Funcionamiento interno | Generación de un reporte |
| D16 | Funcionamiento interno | Estado de la red y alertas |
| D17 | Funcionamiento interno | Decisiones técnicas |
| D18 | Cierre | Resumen |

Las reglas de colaboración están en [AGENTS.md](AGENTS.md).
