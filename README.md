[English](README.en.md) · **Español**

<p align="center"><img src="assets/cabecera.svg" alt="Un vector gira por la esfera de Bloch" width="100%"></p>

# Un qubit en la esfera de Bloch

Crea cualquier estado de un qubit, aplícale puertas H, X, Y y Z, y mira por dónde se mueve. Proyecto de Computación Cuántica (UAX) con Qiskit.

**Autora:** Amaia Martín Grande

**[Abrir la demo en el navegador](https://amg00005.github.io/bloch-sphere-qiskit/)**

[![Vista previa de la demo](assets/demo.png)](https://amg00005.github.io/bloch-sphere-qiskit/)

## Qué demuestra el notebook

- Cada puerta H, X, Y o Z es una rotación de media vuelta. El estado se mueve por la superficie de la esfera y nunca entra dentro.
- Mientras no midas, todo se puede deshacer: aplicar la secuencia al revés recupera el estado original con fidelidad 1.
- Medir a mitad de camino rompe el estado, y ya no se puede volver atrás.
- La fase global no se ve en la esfera. La fase relativa sí.

Incluye además una aplicación con controles para probar estados y secuencias.

## Cómo ejecutarlo

```bash
pip install qiskit qiskit-aer ipywidgets pylatexenc matplotlib jupyter
jupyter notebook bloch_secuencias.ipynb
```

Hecho con Qiskit 2.6.
