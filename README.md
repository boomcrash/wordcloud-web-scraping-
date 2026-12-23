# Nube de palabras de un usuario de Stack Overflow (web scraping)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![BeautifulSoup](https://img.shields.io/badge/BeautifulSoup-4B8BBE)
![WordCloud](https://img.shields.io/badge/WordCloud-2E7D32)

Notebook que obtiene por web scraping las etiquetas (tags) de un usuario de **Stack Overflow en español** y genera nubes de palabras con distintas formas y colores.

![Nube de palabras](docs/nube.png)

## Cómo funciona

1. El usuario ingresa su ID de Stack Overflow en español.
2. `requests` y `BeautifulSoup` leen su perfil y su pestaña de tags.
3. Se valida que el usuario exista y se cuentan sus tags.
4. `WordCloud` genera cuatro nubes con máscaras de distintas formas y el color de fondo que elija el usuario.

## Ejecutar

```bash
pip install wordcloud beautifulsoup4 requests matplotlib pillow numpy pandas
jupyter notebook NUBE_DE_PALABRAS.ipynb
```

También funciona en Google Colab. Si Stack Overflow cambia el HTML de su sitio, los selectores pueden necesitar ajustes.
