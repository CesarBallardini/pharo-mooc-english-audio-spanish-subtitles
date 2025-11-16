# README

## Motivación


El curso _Programación de objetos en vivo con Pharo_ dictado en formato MOOC 
tiene la posibilidad de seleccionar idioma para el audio y los subtítulos.
El audio está disponible en francés o inglés.  Los subtitulos disponen
de más opciones.

Nos interesa ver los videos con audio inglés y subtítulos en castellano.

Mi primer aproximación a este problema fue crear un archivo HTML
que utiliza un reproductor de video basado en Javascript, al cual
le suministramos el URL del archivo de vide y del archivo de subtítulos.
Por problemas de CORS, este enfoque ya no funciona.

La solución actual utiliza un _proxy_ local basado en nginx que
corre dentro de un contenedor Docker, de manera de simplificar 
la instalación en la computadora local.

## Instrucciones de uso

Debes instalar primero las dependencias como se explica en la siguiente sección.

Luego debes levantar el contenedor, abre una terminal y corre:

```bash
docker run -p 8000:80 video-nginx
```

Ahora apunta tu navegador hacia: http://localhost:8000

y ya puedes ver los videos en tu navegador.


## Instalación de las dependencias

* De acuerdo a tu sistema operativo, sigue las instrucciones para instalar Docker.
  * ref: https://docs.docker.com/get-started/get-docker/

* Obtiene el código de este repositorio, abre una terminal y corre lo siguiente:

```bash
cd /algun/directorio/de/trabajo  # Elige un directorio donde vas a dejar este código
git clone https://github.com/CesarBallardini/pharo-mooc-english-audio-spanish-subtitles
cd pharo-mooc-english-audio-spanish-subtitles/
docker build -t video-nginx .
```

Y si, usar un contenedor Docker para correr un proxy nginx para simplemente 
mostrar una página Web con links, parece una
[solución estilo Rube Goldberg](https://es.wikipedia.org/wiki/Rube_Goldberg) :wink:
