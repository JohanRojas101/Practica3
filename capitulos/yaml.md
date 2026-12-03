# Configuración con YAML

Toda la configuración del documento la he puesto en el archivo `_quarto.yml`, que es el que lee Quarto al compilar. Al principio la tenía en la cabecera de `practica3.qmd`, pero la he pasado a este archivo para que la cabecera solo tenga el título y el autor. El archivo que he usado es este:

```yaml
lang: es
number-sections: true

# Configuración de salida por formato
format:
  pdf:
    documentclass: scrartcl
    fontsize: 11pt
    toc: true
    fig-pos: "H"
    lof: true
    tbl-pos: "H"
# Lista de palabras clave del documento
keywords:
  - Markdown
  - LaTeX
  - YAML
```

Con `lang: es` los textos automáticos salen en español (Figura, Tabla de contenidos), y con `number-sections` se numeran los capítulos y apartados. Dentro de `format` está todo lo del PDF: el tipo de documento, el tamaño de letra y el índice general con `toc`.

Para comprobar que los cambios se aplicaban he ido modificando el archivo y compilando otra vez. Al añadir `lof: true` ha aparecido el listado de figuras después del índice, y con `fig-pos: "H"` las figuras han dejado de irse a otras páginas y se quedan donde las pongo en el texto.