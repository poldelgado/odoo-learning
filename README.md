# odoo-learning

Repositorio de aprendizaje de desarrollo en Odoo 18. Contiene la infraestructura Docker y los módulos personalizados desarrollados durante el proceso.

## Requisitos

- [Docker](https://www.docker.com/get-started) con Docker Compose

## Configuración inicial

### 1. Clonar el repositorio

```bash
git clone <url-del-repo>
cd odoo-learning
```

### 2. Crear el archivo de contraseña de la base de datos

Este archivo no está en el repositorio por seguridad. Crearlo manualmente:

```bash
echo "tu_password" > odoo_pg_pass
```

### 3. Levantar los servicios

```bash
docker compose up -d
```

Odoo estará disponible en **http://localhost:8070**.

### 4. Crear la base de datos

En el navegador ir a **http://localhost:8070/web/database/manager** y crear una nueva base de datos con:

- **Master Password:** el valor configurado en `config/odoo.conf` como `admin_passwd` (por defecto: `admin`)
- **Database Name:** el nombre que quieras (ej: `odoo-learning`)
- **Email:** tu email de administrador
- **Password:** tu contraseña de administrador

### 5. Configurar la URL de reportes (necesario para PDFs)

Esta configuración permite que `wkhtmltopdf` cargue los estilos al generar PDFs. Sin esto, los PDFs se generan sin diseño ni logo.

Ir a **Ajustes → Técnico → Parámetros → Parámetros del sistema** (requiere activar modo desarrollador agregando `?debug=1` a la URL) y crear:

| Clave | Valor |
|---|---|
| `report.url` | `http://localhost:8069` |

### 6. Instalar módulos personalizados

Los módulos en `addons/` se montan automáticamente en el contenedor. Para instalarlos:

1. Ir a **Aplicaciones**
2. Activar modo desarrollador si no está activo
3. Hacer clic en **Actualizar lista de aplicaciones**
4. Buscar e instalar los módulos deseados

## Comandos útiles

```bash
# Ver logs en tiempo real
docker compose logs -f web

# Reiniciar Odoo (necesario al modificar archivos Python)
docker compose restart web

# Actualizar un módulo específico
docker compose exec web odoo -u nombre_modulo --stop-after-init

# Detener todo
docker compose down

# Detener y eliminar volúmenes (borra la base de datos)
docker compose down -v
```

## Estructura del repositorio

```
odoo-learning/
├── addons/          # Módulos personalizados
├── config/
│   └── odoo.conf   # Configuración del servidor Odoo
├── docs/            # Documentación y troubleshooting
├── docker-compose.yml
└── .gitignore
```

## Desarrollo de módulos

Cada módulo en `addons/` es un directorio con al menos:

```
mi_modulo/
├── __init__.py
└── __manifest__.py
```

Después de crear o modificar archivos Python, reiniciar el contenedor:

```bash
docker compose restart web
```

Después de modificar solo XML o CSV, basta con actualizar el módulo desde la UI o via CLI:

```bash
docker compose exec web odoo -u mi_modulo --stop-after-init
```

## Troubleshooting

Ver `docs/` para soluciones a problemas conocidos.
