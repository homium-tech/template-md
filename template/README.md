# Nombre del Proyecto

> Una línea que explica qué hace el proyecto y por qué importa.

<!--
PLANTILLA DE DOCUMENTACIÓN
Reemplaza los textos entre < > y borra estos comentarios.
Esta plantilla incluye los archivos .md más comunes de un proyecto.
Borra los que no necesites — ver la tabla "Qué incluir" más abajo.
-->

## Características

- Punto clave 1
- Punto clave 2
- Punto clave 3

## Instalación

```bash
git clone https://github.com/usuario/proyecto
cd proyecto
npm install
cp .env.example .env   # configura tus variables
npm run dev
```

Ver [docs/INSTALL.md](docs/INSTALL.md) para el setup completo.

## Uso

```js
import { algo } from 'proyecto';
algo();
```

## Configuración

| Variable    | Descripción       | Default |
|-------------|-------------------|---------|
| `API_KEY`   | Clave de la API   | —       |
| `PORT`      | Puerto del server | `3000`  |

## Documentación

- [Visión](docs/VISION.md)
- [Arquitectura](docs/ARCHITECTURE.md)
- [Funcionalidades](docs/FEATURES.md)
- [Roadmap](ROADMAP.md)
- [Cómo contribuir](CONTRIBUTING.md)

## Licencia

[MIT](LICENSE)

---

## Qué incluir según el tipo de proyecto

> Borra esta sección y los archivos que no apliquen a tu caso.

| Archivo          | Personal  | Open source | Equipo |
|------------------|-----------|-------------|--------|
| README           | ✅        | ✅          | ✅     |
| CHANGELOG        | recom.    | ✅          | ✅     |
| CLAUDE.md        | si usas IA| opcional    | ✅     |
| CONTRIBUTING     | ❌        | ✅          | ✅     |
| SECURITY         | ❌        | ✅          | ✅     |
| CODE_OF_CONDUCT  | ❌        | ✅          | opc.   |
| ROADMAP          | opcional  | recom.      | ✅     |
| docs/ADR         | opcional  | recom.      | ✅     |
