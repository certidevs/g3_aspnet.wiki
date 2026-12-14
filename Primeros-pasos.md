# Primeros pasos

Guía para restaurar, compilar y ejecutar TALLER .NET en un entorno local.

Documentos relacionados: [Configuración](Configuración) · [Pruebas e integración continua](Pruebas-e-integración-continua) · [Problemas frecuentes](Problemas-frecuentes).

## Requisitos

- Kit de desarrollo (SDK) de .NET 10. [`global.json`](https://github.com/certidevs/g3_aspnet/blob/main/global.json) solicita `10.0.100` y admite una versión posterior de la misma línea (`latestFeature`). Comprueba los que tienes instalados con `dotnet --list-sdks`.
- Git.
- Docker, solo si se va a probar el contenedor.

## Descargar y ejecutar

**Antes de ejecutar:** el perfil `http` usa los ajustes de desarrollo, que eliminan y recrean la base configurada. Comprueba que apunta a una base local de demostración.

Abre una terminal en la carpeta donde quieras descargar el proyecto y ejecuta:

```bash
git clone https://github.com/certidevs/g3_aspnet.git
cd g3_aspnet
dotnet restore G3AspNet.sln
dotnet run --project G3AspNet.csproj --launch-profile http
```

El perfil `http` inicia la aplicación en <http://localhost:5107> con el entorno `Development`. La consola muestra `Now listening on: http://localhost:5107` cuando está lista. También existe un perfil `https`; si el certificado local no es de confianza, consulta [Problemas frecuentes](Problemas-frecuentes).

Comprueba que <http://localhost:5107/health/ready> devuelve `Healthy`. Esta sonda comprueba la conexión a la base. Para entender el ciclo de vida de la base, consulta [Base de datos](Base-de-datos-y-migraciones).

## Compilar y probar

Desde la raíz del repositorio:

```bash
dotnet build G3AspNet.sln
dotnet test G3AspNet.sln
```

Las pruebas han pasado si el resumen final indica `Con error: 0` (en inglés, `Failed: 0`) y el comando termina sin errores.

Las cuentas para iniciar sesión están en [Demostración](Demostración).

Para ejecutar el contenedor, sigue [Despliegue](Despliegue). Para revisar las claves de configuración disponibles, consulta [Configuración](Configuración).
