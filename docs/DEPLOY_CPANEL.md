# Despliegue del CV a cPanel por FTP

## Resumen

Este repositorio publica el sitio estático de [https://jaime.santana.ec](https://jaime.santana.ec)
en la cuenta cPanel de HostDime que sirve ese subdominio. `santana.ec` está
en otro servidor y no es el host FTP del CV.

El workflow [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml)
se ejecuta en cada push a `main`. También puede lanzarse a mano con
**Run workflow**.

No hay build de Composer ni de NPM: el paquete publicado es HTML, CSS, JS e
imágenes ya presentes en el repositorio.

## Contenido publicado

El job arma `.deploy/public/` y sube solo:

- `index.html`
- `assets/css/`
- `assets/js/`
- `assets/img/`
- `assets/vendor/`

No se publican `.github/`, `docs/`, `me.md`, `Readme.md`, `home.html`, `src/`,
`dist/`, Tailwind, `forms/` ni `assets/gsap-member/`.

## Secrets de GitHub

En `dexterx17/cv` → **Settings → Secrets and variables → Actions**, crear:

- `CV_FTP_SERVER`: `jaime.santana.ec`
- `CV_FTP_USERNAME`: usuario FTP de despliegue
- `CV_FTP_PASSWORD`: contraseña FTP de despliegue
- `CV_FTP_SERVER_DIR`: carpeta remota del document root de `jaime.santana.ec`

`ftp.santana.ec` no existe en DNS y no debe usarse como host FTP. El
workflow resuelve `CV_FTP_SERVER` antes de conectar y falla si el nombre no
existe.

`CV_FTP_SERVER_DIR` debe terminar en `/`, por ejemplo `/jaime.santana.ec/`.
Copiar la ruta real desde cPanel (**Domains** / **Subdomains**). Un valor
incorrecto subiría el CV a otra carpeta de la cuenta. El workflow rechaza
`/` y `./` para no publicar sobre la raíz FTP.

No guardar estos valores en archivos del repositorio ni en el workflow.

## Configuración FTP en cPanel

El usuario FTP debe poder escribir en el document root del subdominio
`jaime.santana.ec`. Esa carpeta no es necesariamente la raíz con la que entra
el usuario: hay que indicar la ruta relativa completa en
`CV_FTP_SERVER_DIR`.

Protocolo del workflow: **FTPS explícito**, puerto `21`, timeout `120000` ms.
Si el hosting rechaza FTPS, cambiar `protocol: ftps` por `protocol: ftp` en
el workflow, igual que en otros despliegues cPanel de esta cuenta.

## Primer despliegue

1. Rotar la contraseña FTP en cPanel si se compartió fuera de secretos.
2. Crear los cuatro GitHub Secrets con la clave nueva.
3. Confirmar en cPanel la ruta de `CV_FTP_SERVER_DIR`.
4. Subir el workflow a `main` o ejecutar **Deploy CV to cPanel** a mano.
5. Revisar que el empaquetado, el FTPS y la verificación terminen bien.
6. Abrir [https://jaime.santana.ec](https://jaime.santana.ec) y comprobar el
   título `Jaime Santana | Desarrollo de software y portafolio`.

Los despliegues posteriores se activan con cada push a `main`.

## Verificación

El workflow falla si, después del FTP:

- la portada no responde o no contiene el título actual;
- no cargan `assets/css/style.css` o `assets/js/main.js`.

Smoke-check manual: abrir la portada, el CSS y una imagen de portafolio, por
ejemplo `https://jaime.santana.ec/assets/img/jaime.jpg`.

## Problemas comunes

### El workflow falla por secrets vacíos

Crear los cuatro secrets. GitHub no los expone en logs, pero el job se
detiene si alguno falta.

### FTPS no conecta

Si el log dice `ENOTFOUND` o que el servidor no existe, revisar
`CV_FTP_SERVER`. El valor válido es `jaime.santana.ec`. `ftp.santana.ec` no
resuelve.

Si el DNS ya responde y el error es de TLS o de certificado, probar de
nuevo. El fallback documentado es cambiar `protocol: ftps` por
`protocol: ftp` y relanzar. No poner la contraseña en el YAML.

### El sitio no cambia

Confirmar `CV_FTP_SERVER_DIR` y que el archivo de estado
`.ftp-deploy-sync-state.json` se haya escrito en esa carpeta. Un directorio
equivocado deja el CV publicado fuera de `jaime.santana.ec`.

## Seguridad

Las credenciales FTP deben existir solo como GitHub Secrets y en cPanel. Si
una contraseña se compartió fuera de esos canales, rotarla antes del primer
despliegue.
