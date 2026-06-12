# Cómo contribuir

¡Gracias por tu interés en contribuir! Estas son las pautas para
colaborar en el proyecto.

## Setup local

```bash
git clone https://github.com/usuario/proyecto
cd proyecto
npm install
npm run dev
```

## Flujo de trabajo

1. Crea una rama desde `main`:
   - `feat/mi-funcionalidad` para nuevas funcionalidades
   - `fix/mi-correccion` para correcciones
   - `docs/mi-cambio` para documentación
2. Haz commits siguiendo [Conventional Commits](https://www.conventionalcommits.org/es/):
   - `feat:` nueva funcionalidad
   - `fix:` corrección de error
   - `docs:` cambios en documentación
   - `refactor:` cambios que no añaden funcionalidad ni corrigen errores
3. Abre un Pull Request contra `main` describiendo el cambio.

## Estándares de código

- El linter debe pasar sin errores (`npm run lint`).
- Los tests deben pasar (`npm test`).
- Mantén o mejora la cobertura de tests.

## Reportar errores

Abre un issue describiendo:
- Qué esperabas que pasara.
- Qué pasó en realidad.
- Pasos para reproducirlo.
