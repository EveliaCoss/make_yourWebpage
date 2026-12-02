# Crea tu página web en R

> Guarda este curso en tus favoritos dando clic en la estrella 🌟 de la parte superior derecha 😎.

Guía paso a paso para crear tu **página de inicio en GitHub**, tu **dominio en GitHub Pages** y tu **página web personal con R Markdown** (paquete `postcards`). Son notas que reuní a partir de tutoriales y ejemplos 😊. Espero que te funcionen 💜

📹 Video explicativo en [Google Drive](https://drive.google.com/file/d/1TAgaQlp3EzN5pwZdLfwKPP3vz2EDwkva/view?usp=sharing).

Ejemplo del resultado final: https://eveliacoss.github.io/

## Contenido

0. [Requisitos](#0-requisitos-)
1. [Comandos usados en GitHub y RStudio](#1-comandos-usados-en-github-y-rstudio-)
2. [Miniresumen personal y foto](#2-miniresumen-personal-y-foto-)
3. [Página de inicio en GitHub (README de perfil)](#3-página-de-inicio-en-github-readme-de-perfil-)
4. [GitHub primero, RStudio después](#4-github-primero-rstudio-después-)
5. [Crear tu dominio con GitHub Pages](#5-crear-tu-dominio-con-github-pages-)
6. [Crear tu CV en R (opcional)](#6-crear-tu-cv-en-r-opcional-)
7. [Crear la página web en R](#7-crear-la-página-web-en-r-)
8. [Errores comunes](#8-errores-comunes-)
9. [Referencias](#9-referencias-)

---

## 0. Requisitos ✅

- Una cuenta en [GitHub](https://github.com/).
- [R](https://cran.r-project.org/) y [RStudio](https://posit.co/download/rstudio-desktop/) instalados.
- [Git](https://git-scm.com/downloads) instalado.
- Tu GitHub sincronizado con RStudio. Revisa el material [Conectar a GitHub con SSH](https://eveliacoss.github.io/Workshop_GitGithub2025/Parte1.html).

### Paquetes 📚

- [rmarkdown](https://rmarkdown.rstudio.com/articles_intro.html): documentos dinámicos en R.
- [postcards](https://github.com/seankross/postcards): plantillas de página web personal ([tutorial del creador del paquete](https://github.com/seankross/postcards)).
- [fontawesome](https://rstudio.github.io/fontawesome/): íconos. Busca sus nombres en su [página web](https://fontawesome.com/icons).
- Para el CV (opcional): [pagedown](https://github.com/rstudio/pagedown), [devtools](https://devtools.r-lib.org/) (instala paquetes de GitHub) y [datadrivencv](https://nickstrayer.me/datadrivencv/).

```r
install.packages(c("rmarkdown", "postcards", "fontawesome"))

# Solo si vas a crear tu CV en R
install.packages("devtools")
devtools::install_github("rstudio/pagedown")
devtools::install_github("nstrayer/datadrivencv")
```

---

## 1. Comandos usados en GitHub y RStudio 💻

[![git](https://neurathsboat.blog/post/git-intro/featured.png)](https://neurathsboat.blog/post/git-intro/)

| Comando | Qué hace | En RStudio (pestaña *Git*) |
|---|---|---|
| `git status` | Revisa el estado del proyecto | Lista de archivos modificados |
| `git add` | Agrega cambios | Casilla de la columna *Staged* |
| `git commit` | Comenta (guarda) los cambios | Botón *Commit* |
| `git checkout` | Regresa cambios o cambia de rama | Menú de ramas |
| `git pull` | Actualiza tu copia local desde el repositorio remoto | Flecha **azul** ⬇️ |
| `git push` | Sube tu contenido al repositorio remoto | Flecha **verde** ⬆️ |

`git pull` y `git push` **sincronizan y actualizan el contenido de un repositorio**.

---

## 2. Miniresumen personal y foto 📝

Prepara el contenido de tu página web:

- Escribe un **miniresumen** en texto plano sobre ti, de 5 a 10 líneas.
- Puedes usar [emojis](https://gist.github.com/rxaviers/7360908) para representar tus gustos, intereses o personalidad.
- El texto debe incluir:
  - Tus intereses académicos o personales.
  - Qué te gusta hacer en tu tiempo libre.
  - Qué te motiva a aprender ciencia o programación.
  - Algún dato curioso o divertido sobre ti.
- Elige una **foto** tuya (`.jpg` o `.png`).

Puedes aprender a hacer esta actividad paso a paso con este [tutorial](https://eveliacoss.github.io/LCG2026_Buenas_practicas_presentacion_S4/Dia1_BuenasPracticas.html?panelset_002=repositorios-acad%25C3%25A9micos-y-cient%25C3%25ADficos2#38).

![perfil](figures/EveliaCoss_profile.png)

---

## 3. Página de inicio en GitHub (README de perfil) 🏠

1. En GitHub, crea un repositorio **con el mismo nombre que tu usuario**. Ejemplo: si tu usuario es `EveliaCoss`, el repositorio se llama `EveliaCoss` y queda en https://github.com/EveliaCoss/EveliaCoss
2. Hazlo **público** y marca **Add a README**. GitHub ya trae una plantilla; modifícala con tu miniresumen (Paso 2) y adáptala a tu gusto.
3. Visualiza cómo cambia tu página de inicio en GitHub.

> 💡 Para darle formato puedes usar el [GitHub Profile README Generator](https://rahuldkjain.github.io/gh-profile-readme-generator/).

![inicio](figures/EveliaCoss_inciio.jpg)

---

## 4. GitHub primero, RStudio después 🔄

### 4.1 Clonar el repositorio en RStudio

En RStudio crea un nuevo proyecto: *File* > *New Project* > *Version Control* > *Git*. Pega el URL del repositorio, por ejemplo `https://github.com/mi_usuario/mi_repositorio.git` (o `git@github.com:mi_usuario/mi_repositorio.git` si usas SSH), y da clic en *Create Project*.

Esto genera:

- Un directorio nuevo.
- Un repositorio Git enlazado al repositorio de GitHub.
- Un proyecto en RStudio.

Así ya no necesitas configurar remotos de Git ni rastrear ramas desde la línea de comandos.

### 4.2 Commit, pull y push en RStudio

[![commit](https://comunidadbioinfo.github.io/cdsb2023/img/gitrstudio_comment.png)](https://comunidadbioinfo.github.io/cdsb2023/control-de-versiones-con-github-y-rstudio.html)

1. Con la **flecha azul** haces `pull`. **RECUERDA HACERLO ANTES DE HACER UN PUSH**.
2. Marca con una palomita las cajas blancas de la columna *Staged* de los archivos que quieres subir.
3. Da clic en *Commit*; se abre la siguiente ventana. Escribe un mensaje que describa tus cambios.

![push](https://comunidadbioinfo.github.io/cdsb2023/img/gitrstudio_push.png)

4. Vuelve a dar clic en *Commit* y termina con *Push* (flecha **verde**).

### 4.3 Actividad: edita tu página de inicio desde R

1. Clona en RStudio el repositorio con el nombre de tu usuario (ejemplo: [EveliaCoss/EveliaCoss](https://github.com/EveliaCoss/EveliaCoss)).
2. Edita el `README.md` desde RStudio y sube los cambios a GitHub (commit → pull → push).
3. Visualiza cómo cambia tu página de inicio en GitHub.

---

## 5. Crear tu dominio con GitHub Pages 🌐

1. Desde tu inicio de GitHub crea un nuevo repositorio llamado `usuario.github.io`, sin espacios y cambiando `usuario` por tu nombre de usuario. Ejemplo: `EveliaCoss.github.io`.

   ![repositorio](figures/repositorio.webp)

2. Hazlo **público** 🔓.
3. Agrega un README (opcional).
4. Da clic en **Create repository**.
5. Ve a **Settings** ⚙️ (aquí también puedes corregir el nombre en *General*) > **Pages**, en el menú de la izquierda. En *Build and deployment* > *Source* elige **Deploy from a branch**; en *Branch* cambia *None* por **main** y la carpeta **/(root)** 📂. Da clic en **Save**.

   ![branch](figures/branch.png)

6. Actualiza la página y ten paciencia: a veces GitHub tarda unos minutos. Cuando esté listo, en esa misma sección verás el URL de tu sitio, por ejemplo https://eveliacoss.github.io/ pero con tu usuario.

   ![config](figures/EveliaCoss_webpages_config.png)
   ![dominio](figures/dominio.png)

7. Tu repositorio mostrará este símbolo con palomita verde, que confirma que tienes una página web en GitHub.

   ![logo](figures/logo_githubpages.png)

> 📌 En este punto debes tener **dos repositorios**:
>
> - `usuario/usuario` (ej. `EveliaCoss/EveliaCoss`): el README de tu página de inicio.
> - `usuario/usuario.github.io` (ej. `EveliaCoss/EveliaCoss.github.io`): tu dominio para sitios web.

![repositorios](figures/EveliaCoss_repositorios.png)

---

## 6. Crear tu CV en R (opcional) 📄

Si quieres un botón con tu CV en tu página web:

1. Crea tu CV en R siguiendo las instrucciones de [Make_yourCV](https://github.com/EveliaCoss/Make_yourCV) o el [video](https://drive.google.com/file/d/1TAgaQlp3EzN5pwZdLfwKPP3vz2EDwkva/view?usp=sharing) 📹.
2. Crea un nuevo repositorio público llamado `CV` y actívale GitHub Pages igual que en el [Paso 5](#5-crear-tu-dominio-con-github-pages-) (*Settings* > *Pages* > *main* > */(root)* > *Save*).
3. Sube los archivos de tu CV. Como mínimo:

   - ✅ `cached_positions.rds`
   - ✅ `cv_usuario.html`: el archivo renderizado.
   - ✅ `cv_usuario.rmd`: editado por ti.
   - ✅ `cv_printing_functions.R`
   - ✅ `render_cv.R`: editado por ti.
   - 🔲 `paquetes.R`: solo trae la lista de paquetes (no es indispensable).

   ![files](figures/files.png)

Tu CV quedará en `https://usuario.github.io/CV/cv_usuario.html`. En mi [GitHub](https://github.com/EveliaCoss/CV) encuentras el ejemplo de mis archivos.

---

## 7. Crear la página web en R 🎨

### 7.1 Abre tu dominio en RStudio

Clona el repositorio `usuario.github.io` como nuevo proyecto en RStudio ([Paso 4.1](#41-clonar-el-repositorio-en-rstudio)). Copia tu foto dentro de esa carpeta.

### 7.2 Crea el archivo `index.Rmd`

Tienes dos opciones:

- **Desde la plantilla:** *File* > *New File* > *R Markdown...* > *From Template* > elige una plantilla de **postcards**. Guárdalo en la raíz del proyecto con el nombre **`index.Rmd`**.
- **Desde mi ejemplo:** descarga el [`index.Rmd` de mi dominio](https://github.com/EveliaCoss/EveliaCoss.github.io/blob/main/index.Rmd) y cópialo a tu proyecto.

> ⚠️ El archivo debe llamarse `index.Rmd` para que al renderizarlo genere `index.html`, la página que GitHub Pages muestra por defecto.

### 7.3 Edita el YAML

El YAML es el encabezado entre `---` en la parte superior de `index.Rmd`:

```yaml
---
title: "Evelia Coss"
image: "yo_azul.jpg"
links:
  - label: '`r fontawesome::fa(name = "linkedin", fill = "steelblue")` LinkedIn'
    url: "https://www.linkedin.com/in/tu_usuario/"
  - label: '`r fontawesome::fa(name = "github", fill = "steelblue")` GitHub'
    url: "https://github.com/tu_usuario/"
  - label: '`r fontawesome::fa(name = "envelope", fill = "steelblue")` Mail'
    url: "mailto:tu_correo@gmail.com"
  - label: '`r fontawesome::fa(name = "user", fill = "steelblue")` CV'
    url: "https://tu_usuario.github.io/CV/cv_usuario.html"
output:
  postcards::jolla
---
```

Campos por cambiar:

- ☑️ `title`: tu nombre entre comillas.
- ☑️ `image`: el nombre de tu foto con su extensión (debe estar en la misma carpeta que `index.Rmd`).
- ☑️ `links`: un botón por cada enlace. En `label` cambia el ícono (`name`) y el texto; en `url` pon tu enlace. Busca más íconos en [Font Awesome](https://fontawesome.com/icons).
- ☑️ `output`: el estilo de la página. Opciones: `postcards::jolla`, `postcards::jolla_blue`, `postcards::trestles`, `postcards::onofre` y `postcards::solana`. Míralas en el [repositorio de postcards](https://github.com/seankross/postcards).

El botón `CV` enlaza al CV que subiste en el [Paso 6](#6-crear-tu-cv-en-r-opcional-). Si no tienes CV, borra ese bloque.

Debajo del YAML va el contenido de tu página. Ahí pega tu miniresumen (Paso 2) y agrega secciones como *Bio*, *Educación* o *Experiencia*:

````markdown
```{r, include=FALSE}
library(fontawesome)
```

#### **Bio**

Me interesan la regulación génica y la bioinformática 🧬...

#### **Educación**

**Licenciatura en ...** | Universidad | 2024 - presente
````

### 7.4 Renderiza y publica

1. Da clic en **Knit** para generar `index.html`. Revisa el resultado en la ventana de vista previa.
2. Sube los cambios a GitHub ([Paso 4.2](#42-commit-pull-y-push-en-rstudio)): marca `index.Rmd`, `index.html` y tu foto en *Staged* → *Commit* → *Pull* → *Push*.
3. Espera unos minutos y abre `https://usuario.github.io/` 🎉

Cada vez que edites tu página repite: editar `index.Rmd` → *Knit* → *Commit* → *Pull* → *Push*.

---

## 8. Errores comunes 🆘

- **La página sale en blanco o con error 404:** confirma que `index.html` está en la raíz de la rama `main` y que *Settings* > *Pages* apunta a `main` / `/(root)`. Revisa el estado del despliegue en la pestaña *Actions* del repositorio.
- **No aparece mi foto:** el nombre en `image:` debe coincidir exactamente (mayúsculas y extensión) con el archivo, y la foto debe estar subida a GitHub.
- **No puedo hacer push:** haz *Pull* primero. Si hay conflictos, resuélvelos, haz *Commit* y vuelve a intentar.
- **Me equivoqué en Git:** en [Oh Shit, Git!?!](https://ohshitgit.com/) aprendes a resolver los errores más comunes.

![merge conflict](figures/github_mergeconflic.png)

Imagen tomada de [Allison Horst](https://allisonhorst.com/git-github).

---

## 9. Referencias 📖

- Libro del curso: [Taller de Cómputo 2026](https://eveliacoss.github.io/Mt2026_Taller_Computo_libro/), capítulos [Actividad 1 y 2](https://eveliacoss.github.io/Mt2026_Taller_Computo_libro/s5_actividades1y2.html) y [Resumen y Práctica Final](https://eveliacoss.github.io/Mt2026_Taller_Computo_libro/cap23.html).
- [Creación de un sitio de GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/creating-a-github-pages-site)
- [GitHub Profile README Generator](https://rahuldkjain.github.io/gh-profile-readme-generator/)
- [postcards](https://github.com/seankross/postcards), de Sean Kross.
- Evelia Coss: [Workshop sobre Git / GitHub 2025](https://eveliacoss.github.io/Workshop_GitGithub2025/)
- Haydeé Peruyero: [Cómputo científico para el análisis de datos](https://haydeeperuyero.github.io/Computo_Cientifico/)
- Alejandra Medina: [Control de versiones con GitHub y RStudio](https://comunidadbioinfo.github.io/cdsb2023/control-de-versiones-con-github-y-rstudio.html)

---

💜 Si llegaste al final 🌟 y quieres decorar tus propios README con emojis, aquí tienes la [lista completa de emojis](https://gist.github.com/rxaviers/7360908). Solo cópialos y pégalos sin miedo 😏.

Cursos hechos con amor 💜 · Dra. Evelia Coss
