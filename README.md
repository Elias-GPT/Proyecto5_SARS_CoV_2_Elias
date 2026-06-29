# Proyecto 5: Análisis del genoma de SARS-CoV-2

**Nombre:** Elias Aaron Duran Rivera  
**UEA:** Cómputo Científico  
**Número de acceso:** NC_045512.2  

## Descripción

Este proyecto descarga desde NCBI el genoma completo de SARS-CoV-2 y sus secuencias codificantes (CDS), realiza análisis básico de composición de nucleótidos, calcula el odds ratio/estadístico rho de dinucleótidos y traduce las secuencias codificantes a proteínas.

## Archivos principales

- `Proyecto5_SARS_CoV_2_Elias_Aaron_Duran_Rivera.ipynb`: notebook principal de Jupyter.
- `README.md`: descripción del proyecto.
- `requirements.txt`: paquetes requeridos.

## Cómo correrlo

1. Abrir Jupyter Notebook.
2. Entrar a la carpeta del proyecto.
3. Abrir el notebook `.ipynb`.
4. Ejecutar todas las celdas con `Cell > Run All`.
5. Exportar el notebook a HTML desde `File > Save and Export Notebook As > HTML` o `File > Download as > HTML`.

## Paquetes necesarios

- biopython
- pandas
- numpy
- matplotlib

## Referencia

Wang Y. et al. (2020). *Human SARS-CoV-2 has evolved to reduce CG dinucleotide in its open reading frames*. Scientific Reports 10:12331.
