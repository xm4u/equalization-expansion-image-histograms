# Expansión y Ecualización de Histogramas

Aplicación de escritorio para analizar y mejorar imágenes mediante histogramas de intensidad.

## Funcionalidades

- Abrir imágenes en formato PNG, JPG y JPEG.
- Detectar imágenes a color o en escala de grises.
- Mostrar histogramas de intensidad y canales RGB.
- Convertir imágenes a escala de grises.
- Aplicar ecualización de histogramas.
- Aplicar expansión de histogramas con rangos personalizados.
- Visualizar la imagen procesada junto con su histograma.

## Tecnologías

- C#
- Windows Forms
- .NET Framework 4.7.2
- Visual Studio

## Estructura

```text
ProyectoMA475/
├── ProyectoMA475/
│   ├── ImageProcessor.cs
│   ├── Pixel.cs
│   ├── FRM_Main.cs
│   ├── FRM_Cambios.cs
│   └── Caratula.cs
└── SLN_TP.sln

Imagenes de prueba/
└── paraExpansion/
```

## Requisitos

- Windows
- Visual Studio con soporte para .NET Framework 4.7.2

## Ejecución

1. Abrir `ProyectoMA475/SLN_TP.sln` en Visual Studio.
2. Restaurar las referencias del proyecto si Visual Studio lo solicita.
3. Compilar la solución.
4. Ejecutar el proyecto.

Desde la aplicación se puede cargar una imagen y seleccionar la operación de procesamiento desde el menú lateral.

## Archivos ignorados

El repositorio excluye archivos generados por Visual Studio y .NET, como `.vs`, `bin`, `obj` y los instaladores compilados.
