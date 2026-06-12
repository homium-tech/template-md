# Instalación

## Requisitos previos

- Node.js >= 18
- <Otros requisitos: base de datos, claves de API, etc.>

## Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/usuario/proyecto
cd proyecto

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno
cp .env.example .env
# Edita .env con tus valores

# 4. Arrancar en desarrollo
npm run dev
```

## Variables de entorno

| Variable    | Descripción       | Requerida |
|-------------|-------------------|-----------|
| `API_KEY`   | Clave de la API   | Sí        |
| `PORT`      | Puerto del server | No        |

## Problemas comunes

**<Error frecuente 1>**
<Cómo resolverlo.>
