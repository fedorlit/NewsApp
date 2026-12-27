<h1 align="center">NewsApp</h1>

<p align="center">Titulares de actualidad por categorías, con vista previa y lectura del artículo completo dentro de la app.</p>

<p align="center">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white">
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white">
  <img alt="Hilt" src="https://img.shields.io/badge/Hilt-2196F3?style=for-the-badge&logoColor=white">
  <img alt="Retrofit" src="https://img.shields.io/badge/Retrofit-48B983?style=for-the-badge&logo=square&logoColor=white">
  <img alt="MVVM" src="https://img.shields.io/badge/MVVM-FF6F00?style=for-the-badge&logoColor=white">
</p>

## Demo

<div align="center">

https://github.com/user-attachments/assets/ebe15d32-8e59-4fea-87c1-cc357c14cb81

</div>

| Inicio | Vista previa | Artículo |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/3d49ac82-f9d5-4765-8c6a-97847175086f" width="240" alt="Lista de noticias"> | <img src="https://github.com/user-attachments/assets/04288baf-8a82-47f2-9164-e8203222c573" width="240" alt="Vista previa de una noticia"> | <img src="https://github.com/user-attachments/assets/303a8e29-096b-4fd9-b5a0-891a46baf55c" width="240" alt="Artículo abierto"> |

## Funciones

- Noticias por categorías: general, negocios, salud, ciencia, deportes, tecnología y entretenimiento.
- Vista previa en un panel inferior antes de abrir la noticia.
- Artículo completo dentro de la app.
- Mensaje de error con opción de reintentar.

## Tecnologías

| Área | Herramienta |
| --- | --- |
| Interfaz | Jetpack Compose, Navigation Compose |
| Inyección de dependencias | Hilt |
| Red | Retrofit |
| Imágenes | Coil |
| Asincronía | Corrutinas de Kotlin |
| Datos | [NewsAPI](https://newsapi.org/) |

## Arquitectura

Clean Architecture con MVVM:

```
data/          NewsApi y NewsRepositoryImpl
domain/        modelos e interfaz del repositorio
presentation/  pantallas, componentes y NewsScreenViewModel
di/            módulos de Hilt
```

## Cómo ejecutarlo

```bash
git clone https://github.com/fedorlit/NewsApp.git
```

1. Consigue una clave gratuita en [newsapi.org](https://newsapi.org/register).
2. Ponla en `API_KEY`, dentro de `app/src/main/java/com/example/newsapp/data/remote/NewsApi.kt`.
3. Abre el proyecto en Android Studio y ejecuta `app`. Requiere Android 5.0 (API 21) o superior.

## Autor

**Fedor Litvinov** · [GitHub](https://github.com/fedorlit) · [Portfolio](https://fedorlitvinov.com)
