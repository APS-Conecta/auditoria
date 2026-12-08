<!--
  SPDX-FileCopyrightText: 2026 APS Conecta
  SPDX-License-Identifier: AGPL-3.0-or-later
-->
# Auditoría

Registra en el registro de auditoría de Nextcloud cada escritura que el usuario confirma a la IA de la suite.

[![Estado de CI](https://github.com/APS-Conecta/auditoria/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/APS-Conecta/auditoria/actions/workflows/ci.yml)
[![Licencia: AGPL-3.0-or-later](https://img.shields.io/badge/licencia-AGPL--3.0--or--later-blue)](LICENSE)

## Qué hace

- Ofrece una ruta OCS, `POST /ocs/v2.php/apps/auditoria/api/v1/escrituras`, que recibe la herramienta (`tool`) y el identificador del objeto (`objectId`) de una escritura confirmada.
- Emite por cada escritura el evento `CriticalActionPerformedEvent`, que la aplicación `admin_audit` escribe en `audit.log`: el usuario de la sesión, la herramienta y el identificador del objeto, nunca su contenido.
- Acepta solo a la ExApp `mcp_connector`, el conector MCP de la suite, autenticada por AppAPI en nombre de un usuario. Una llamada sin usuario recibe HTTP 401; la de otra ExApp o la que el usuario hace con su propia contraseña recibe HTTP 403.
- Rechaza con HTTP 400 la llamada sin herramienta o sin identificador del objeto.

## Estructura

```text
auditoria/
├── .github/                  los flujos de CI (ci.yml) y de publicación de versiones (release.yml)
├── appinfo/                  info.xml: identificador, versión y dependencias de la aplicación
├── lib/                      el controlador de la ruta OCS
├── LICENSES/                 el texto de la licencia que cita cada encabezado SPDX
├── tests/                    pruebas unitarias y de integración, con una ExApp de prueba
├── AGENTS.md                 reglas de trabajo para agentes de código, en inglés
├── compose.dev.yaml          Nextcloud 34 desechable para las pruebas de integración
├── composer.json             dependencias de desarrollo y carga automática de clases
├── Dockerfile.test           imagen de PHP 8.2 con Composer para las pruebas unitarias
├── LICENSE                   el texto de la licencia AGPL-3.0-or-later
├── Makefile                  objetivos de la compuerta local
└── REUSE.toml                licencia de los archivos que no admiten encabezado
```

## Requisitos

- Nextcloud 34 y PHP 8.2 o superior (`appinfo/info.xml`).
- `admin_audit` habilitada y sus líneas de nivel info admitidas en el registro: con el nivel predeterminado (warn), Nextcloud descarta cada entrada salvo que `log.condition` la deje pasar, como hace el objetivo `instance-up` del `Makefile`.
- Para desarrollar: Docker con `docker compose`, GNU Make y Git. Las pruebas corren en contenedores:
  - PHP 8.2 con Composer 2 (`Dockerfile.test`), PHPUnit 10.5.66 y `nextcloud/ocp` 34.0.5 (`composer.lock`);
  - Nextcloud 34.0.5 (`compose.dev.yaml`);
  - REUSE 6, la imagen `fsfe/reuse:6` de `reuse-action` v6.0.0 (`.github/workflows/ci.yml`).

## Instalación

La aplicación no forma parte de la suite: el manifiesto de la suite no la incluye. Tampoco tiene una versión firmada publicada, de modo que no hay paquete que instalar.

## Inicio rápido de desarrollo

1. Clonar el repositorio y entrar en él:

   ```bash
   git clone https://github.com/APS-Conecta/auditoria.git
   cd auditoria
   ```

2. Ejecutar las pruebas unitarias en un contenedor de PHP 8.2, sin Nextcloud:

   ```bash
   make test
   ```

3. Levantar un Nextcloud 34 desechable con `admin_audit`, AppAPI y la aplicación habilitadas:

   ```bash
   make instance-up
   ```

4. Ejecutar las pruebas de integración, que llaman a la ruta y leen el resultado en `audit.log`:

   ```bash
   make test-integration
   ```

5. Eliminar la instancia y sus volúmenes:

   ```bash
   make instance-clean
   ```

6. Comprobar la licencia de cada archivo con REUSE:

   ```bash
   docker run --rm --volume "$PWD":/data fsfe/reuse:6 lint
   ```

## Publicación de versiones

`release.yml` empaqueta la aplicación en cada pull request. Una etiqueta `v*` igual a `v` seguida de la versión de `appinfo/info.xml` la firma y la publica desde el entorno `release`. Las etiquetas, ese entorno y sus secretos de firma corresponden a la persona propietaria del repositorio.

1. Fijar la nueva versión en `<version>` de `appinfo/info.xml` mediante un pull request y fusionarlo.
2. Leer la versión en `main`:

   ```bash
   git switch main
   git pull
   version=$(sed -n 's:.*<version>\(.*\)</version>.*:\1:p' appinfo/info.xml)
   ```

3. Crear la etiqueta y subirla:

   ```bash
   git tag "v$version"
   git push origin "v$version"
   ```

## Documentación

- [Auditoría](https://aps-conecta.github.io/documentation/desarrollo/auditoria.html): la ruta, quién registra, los rechazos, el nivel de registro y la publicación.
- [Novedades de auditoria](https://aps-conecta.github.io/documentation/proyecto/novedades/auditoria.html): los cambios visibles, agrupados por versión.

## Licencia

AGPL-3.0-or-later; véase [`LICENSE`](LICENSE). Los avisos y licencias de la organización están en el [aviso legal](https://aps-conecta.github.io/documentation/aviso.html).
