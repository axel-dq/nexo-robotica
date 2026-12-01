# Nexo Robótica

![Nexo Robótica](./assets/images/logo-white.svg)

Repositorio oficial de la página web para [nexorobotica.net.ar](https://nexorobotica.net.ar). Desarrollado con Nextjs y publicado estáticamente.

## Desarrollo

Para ejecutar la página web en modo desarrollo clonar este repositorio, ejecutar `pnpm install` para instalar todas las dependencias y después `pnpm run dev` para iniciar el servidor de desarrollo.

Al hacer `git push` en la rama `dev` un [workflow](.github/workflows/deploy-dev.yml) será ejecutado que dezplegara la página a github-pages bajo la dirección `https://github.com/usuario/nombre-de-repositorio`. Esto es con fines de desarrollo y no debería ser utilizado como la versión definitiva. Para que el workflow sea ejecutado correctamente requiere un entorno configurado en Github llamado `github-pages` con la variable de entorno `NEXT_PUBLIC_BASE_PATH_DEV=/nombre-de-repositorio`.

## Producción

El dezpliegue del código en un entorno de producción está a cargo de [deploy github action](.github/workflows/deploy.yml). Para que el workflow se ejecute exitosamente requiere de la siguiente configuración en el repositorio de Github.

1. Crear un entorno llamado `Production`.
2. Agregar la variable de entorno `NEXT_PUBLIC_URL` que es el URL público de la página (actualmente https://nexorobotica.net.ar).
3. Agregar los secretos de entorno `FTP_SERVER` (Dirección del servidor que corre la página), `FTP_USERNAME` (nombre de usuario del servidor), `FTP_PASSWORD` (contraseña del servidor).

Una vez configurado, hacer `git push` a la rama `main` y todos los cambios se verán reflejados una vez terminado el workflow.
