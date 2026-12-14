<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/certidevs/g3_aspnet/blob/main/wwwroot/images/logo-net-header-dark.png?raw=true">
    <img src="https://github.com/certidevs/g3_aspnet/blob/main/wwwroot/images/logo-net-header.png?raw=true" alt="Logotipo de TALLER .NET: la silueta de un coche sobre las letras .NET y el texto «Taller de mecánica»" width="300">
  </picture>
</p>

<h1 align="center">TALLER .NET</h1>

<p align="center">
  Aplicación web para gestionar un taller mecánico: vehículos, reparaciones, recambios y clientes en un solo lugar.
</p>

<p align="center">
  <a href="https://github.com/certidevs/g3_aspnet/actions/workflows/build-and-test.yml"><img src="https://github.com/certidevs/g3_aspnet/actions/workflows/build-and-test.yml/badge.svg?branch=main" alt="Estado de las pruebas"></a>
  <a href="https://github.com/certidevs/g3_aspnet/actions/workflows/deploy-gcp.yml"><img src="https://github.com/certidevs/g3_aspnet/actions/workflows/deploy-gcp.yml/badge.svg?branch=main" alt="Estado del despliegue en Cloud Run"></a>
  <br>
  <img src="https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white" alt=".NET 10">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white" alt="ASP.NET Core MVC">
  <img src="https://img.shields.io/badge/PostgreSQL-Cloud%20SQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL en Cloud SQL">
  <img src="https://img.shields.io/badge/SQLite-local-003B57?logo=sqlite&logoColor=white" alt="SQLite en local">
  <img src="https://img.shields.io/badge/Docker-imagen-2496ED?logo=docker&logoColor=white" alt="Imagen Docker">
  <img src="https://img.shields.io/badge/Google%20Cloud-Cloud%20Run-4285F4?logo=googlecloud&logoColor=white" alt="Desplegada en Google Cloud Run">
</p>

<p align="center">
  <a href="https://g3-aspnet-637890540869.europe-southwest1.run.app/"><b>🚗 Demo en línea</b></a> ·
  <a href="Guías-por-rol">🧭 Guías por rol</a> ·
  <a href="#documentación">📖 Documentación</a> ·
  <a href="https://github.com/certidevs/g3_aspnet/wiki">📚 Wiki</a> ·
  <a href="Guía-de-contribución">🤝 Contribuir</a>
</p>

![Portada pública de TALLER .NET: cabecera con el lema «Tu coche, en buenas manos», botones para acceder o crear una cuenta y contadores de vehículos atendidos, reparaciones terminadas, trabajos en curso y recambios en almacén](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/capturas/portada.png?raw=true)

> [!NOTE]
> TALLER .NET es un proyecto formativo del Grupo 3. La [demo en línea](https://g3-aspnet-637890540869.europe-southwest1.run.app/) usa datos ficticios; sus cuentas están en [Cuentas realistas de producción](Demostración#cuentas-realistas-de-producción).

## Contenido

- [Qué ofrece a cada perfil](#qué-ofrece-a-cada-perfil)
- [Funciones principales](#funciones-principales)
- [Tecnologías](#tecnologías)
- [Ejecutar en local](#ejecutar-en-local)
- [Compilar y probar](#compilar-y-probar)
- [Documentación](#documentación)
- [Equipo](#equipo)

## Qué ofrece a cada perfil

El personal registra vehículos y reparaciones, asigna mecánicos y controla el stock. Cada cliente consulta el estado y el coste de los trabajos de sus vehículos. Al iniciar sesión, cada perfil ve un panel con lo que le toca hacer.

| 🛠️ Administración | 🔧 Mecánico |
|---|---|
| ![Panel de administración: contadores de reparaciones abiertas, listas para entregar, con retraso y recambios con stock bajo; tabla de vehículos pendientes de entregar, recambios por reponer y carga de trabajo por mecánico](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/capturas/panel-administracion.png?raw=true) | ![Panel del mecánico: contadores de reparaciones pendientes, en progreso y esperando recambios; tarjeta del siguiente trabajo con el botón «Empezar» y lista de sus reparaciones abiertas](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/capturas/panel-mecanico.png?raw=true) |
| Ve el estado de todo el taller, los vehículos listos para entregar, los recambios por reponer y la carga de cada mecánico. También gestiona las cuentas de usuario. | Ve su siguiente trabajo y sus reparaciones abiertas, cambia su estado y añade las piezas que usa. |
| **👤 Cliente** | **🧾 Detalle de una reparación** |
| ![Panel del cliente: aviso de reparación terminada, contadores de vehículos, trabajos en el taller, listos para recoger y entregados, y una tarjeta por vehículo con el progreso de su reparación](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/capturas/panel-cliente.png?raw=true) | ![Detalle de una reparación entregada: vehículo, mecánico, fechas, mano de obra de 45 € más dos piezas, coste total de 95,80 € sin IVA y botón «Descargar factura»](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/capturas/detalle-reparacion.png?raw=true) |
| Sigue el progreso de las reparaciones de sus vehículos y recibe un aviso cuando puede recogerlos. | Desglosa la mano de obra y las piezas usadas. Cuando la reparación está cerrada, permite descargar la factura en PDF. |

Una cuenta recién creada tiene el rol User: ve los datos de contacto y el horario del taller y gestiona su perfil hasta que un administrador le asigna otro rol. Las [guías por rol](Guías-por-rol) explican el uso paso a paso.

## Funciones principales

- 🚗 **Vehículos:** matrícula, propietario, kilometraje y foto, con miniatura generada en el servidor.
- 🔧 **Reparaciones:** pasan por los estados «Pendiente», «En progreso», «Esperando recambios», «Lista para entregar» y «Entregada».
- 📦 **Recambios y stock:** cada pieza añadida a una reparación descuenta el stock, y los paneles avisan cuando un recambio baja del mínimo.
- 🧾 **Costes y facturas:** el coste total suma la mano de obra y las piezas; la factura se genera en PDF.
- 🔐 **Cuentas y seguridad:** cuatro perfiles con permisos distintos, verificación en dos pasos (2FA) con una aplicación autenticadora y foto de perfil.
- 📈 **Operación:** comprobaciones de salud en `/health/live` y `/health/ready`, y registros, métricas y trazas con OpenTelemetry.

## Tecnologías

| Área | Tecnología |
|---|---|
| Aplicación web | .NET 10, ASP.NET Core MVC y vistas Razor |
| Interfaz | AdminLTE, Bootstrap, Font Awesome y Chart.js |
| Datos | Entity Framework Core 10 con SQLite en local y PostgreSQL en producción |
| Cuentas | ASP.NET Core Identity con cookies y verificación en dos pasos |
| Documentos e imágenes | QuestPDF para las facturas y SkiaSharp para las miniaturas |
| Observabilidad | OpenTelemetry |
| Pruebas | xUnit con pruebas unitarias y de integración |
| Despliegue | Docker, Google Cloud Run y Cloud SQL, con GitHub Actions y Cloud Build |

<details>
<summary><b>Ver la arquitectura en producción</b></summary>

![Arquitectura de TALLER .NET en producción: el navegador entra por HTTPS a Cloud Run, que usa Cloud SQL PostgreSQL, Cloud Storage y Secret Manager; GitHub publica las versiones con Cloud Build y Artifact Registry. Todo está en la región de Madrid de Google Cloud](https://github.com/certidevs/g3_aspnet/blob/main/docs/img/arquitectura-gcp-taller.jpg?raw=true)

La [guía de producción](Guía-de-producción) explica cada pieza sin tecnicismos, y [Docker y Google Cloud](Despliegue) detalla cómo desplegarla.

</details>

## Ejecutar en local

Necesitas Git y el kit de desarrollo (SDK) de .NET 10 que admite [`global.json`](https://github.com/certidevs/g3_aspnet/blob/main/global.json). El perfil local usa SQLite.

> [!WARNING]
> Con los ajustes de desarrollo, cada arranque elimina y recrea la base configurada. Usa una base dedicada a la demo.

Abre una terminal en la carpeta donde quieras descargar el proyecto y ejecuta:

```bash
git clone https://github.com/certidevs/g3_aspnet.git
cd g3_aspnet
dotnet restore G3AspNet.sln
dotnet run --project G3AspNet.csproj --launch-profile http
```

Abre <http://localhost:5107>. Si ves la portada del taller, la aplicación funciona.

> [!TIP]
> Las cuentas de ejemplo de cada perfil están en [Demostración](Demostración). En ese recorrido, el mecánico crea una reparación y añade una pieza; el taller ve el descuento de stock y el cliente consulta el coste desde su propia cuenta.

## Compilar y probar

Desde la raíz, después de restaurar las dependencias:

```bash
dotnet build G3AspNet.sln -c Release --no-restore
dotnet test G3AspNet.sln -c Release --no-build
```

Las pruebas han pasado si el resumen final indica `Con error: 0` (en inglés, `Failed: 0`) y el comando termina sin errores.

## Documentación

| Quiero… | Por dónde empezar |
|---|---|
| 🚀 Ejecutar por primera vez | [Primeros pasos](Primeros-pasos), [configuración](Configuración) y [problemas frecuentes](Problemas-frecuentes) |
| 🧭 Usar el taller | [Guías por rol](Guías-por-rol), [guía funcional](Guía-funcional), [permisos por rol](Autenticación-y-roles) y [pruebas manuales](Pruebas-manuales) |
| 🎤 Presentar el proyecto | [Demo en directo](Demostración), [guion de 9 diapositivas](Guion-de-9-diapositivas) y [material de presentación](Presentación-externa) |
| 💻 Desarrollar | [Arquitectura MVC](Arquitectura), [controladores y vistas](Controladores-y-vistas), [modelo de datos](Modelo-de-datos), [reparaciones](https://github.com/certidevs/g3_aspnet/blob/main/docs/documentacion-tecnica-reparaciones.md) y [sistema de diseño](https://github.com/certidevs/g3_aspnet/blob/main/DESIGN.md) |
| ☁️ Desplegar | [Guía de producción sin tecnicismos](Guía-de-producción), [Docker y Google Cloud](Despliegue), [persistencia y migraciones](Base-de-datos-y-migraciones) y [observabilidad](Observabilidad) |
| 🤝 Contribuir | [Flujo de trabajo](Guía-de-contribución), [IDE](Guía-de-IDE), [dependencias](Dependencias) y [pruebas e integración continua](Pruebas-e-integración-continua) |
| 🗂️ Consultar el historial | [Planificación](Planificación), [informe de Identity del 16 de noviembre](Informe-de-Identity-(histórico)) y [pulido visual](https://github.com/certidevs/g3_aspnet/blob/main/docs/uiux.md) |

## Equipo

Grupo 3:

<table>
  <tr>
    <td align="center"><a href="https://github.com/irilopa"><img src="https://github.com/irilopa.png?size=100" width="80" alt=""><br><sub><b>Iván López</b></sub></a></td>
    <td align="center"><a href="https://github.com/Rafa-Gamero"><img src="https://github.com/Rafa-Gamero.png?size=100" width="80" alt=""><br><sub><b>Rafa Gamero</b></sub></a></td>
    <td align="center"><a href="https://github.com/ricardohsm1996"><img src="https://github.com/ricardohsm1996.png?size=100" width="80" alt=""><br><sub><b>Ricardo Horcajo</b></sub></a></td>
    <td align="center"><a href="https://github.com/rubogar"><img src="https://github.com/rubogar.png?size=100" width="80" alt=""><br><sub><b>Rubén García</b></sub></a></td>
  </tr>
</table>

Con aportaciones de los mentores Alan Sastre ([alansastre](https://github.com/alansastre)) y María del Olmo ([mariadelolmo-cdevs](https://github.com/mariadelolmo-cdevs)).

## Licencia

El repositorio no tiene un archivo de licencia general. Las licencias de los componentes de terceros se conservan con sus recursos.
