# Fix: PDF de reportes sin plantilla ni logo (Docker)

## Síntoma

El PDF generado desde Odoo (cotizaciones, facturas, etc.) muestra solo los datos del documento — cliente, productos, totales — pero **sin logo, sin colores, sin diseño de la plantilla elegida**. El pie de página puede aparecer como texto plano.

## Causa

Odoo usa `wkhtmltopdf` para renderizar PDFs. Al generarlos, `wkhtmltopdf` necesita hacer requests HTTP internos para cargar los assets del reporte (CSS, imágenes, logo de la empresa).

En entornos Docker, esos requests fallan con `ConnectionRefusedError` porque `wkhtmltopdf` intenta conectarse a `localhost` desde dentro del contenedor y no llega al servidor Odoo. Sin los estilos, el HTML se renderiza en crudo — sin diseño.

Confirmación en los logs del contenedor:

```
WARNING odoo.addons.base.models.ir_actions_report: wkhtmltopdf: Exit with code 1 due to network error: ConnectionRefusedError
```

## Diagnóstico

```bash
docker compose logs web | grep -i "wkhtmltopdf\|ConnectionRefused"
```

Si aparece `ConnectionRefusedError`, el problema es este.

## Solución

Setear el parámetro `report.url` en la base de datos de Odoo para que use la URL correcta internamente. Hay dos formas:

### Opción A — Desde la interfaz web

1. Ir a **Ajustes → Técnico → Parámetros → Parámetros del sistema**
   (requiere modo desarrollador activo: agregar `?debug=1` a la URL)
2. Buscar `report.url`
3. Si no existe, crear con:
   - **Clave:** `report.url`
   - **Valor:** `http://localhost:8069`
4. Guardar. No requiere reiniciar.

### Opción B — Vía API (sin entrar a la UI)

```bash
curl -s -c /tmp/odoo_cookies.txt \
  -X POST http://localhost:8070/web/session/authenticate \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"call","params":{"db":"NOMBRE_DB","login":"USUARIO","password":"CONTRASEÑA"}}'

curl -s -b /tmp/odoo_cookies.txt \
  -X POST http://localhost:8070/web/dataset/call_kw \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc":"2.0","method":"call",
    "params":{
      "model":"ir.config_parameter",
      "method":"set_param",
      "args":["report.url","http://localhost:8069"],
      "kwargs":{}
    }
  }'
```

Reemplazar `NOMBRE_DB`, `USUARIO` y `CONTRASEÑA` con los valores reales.

## Notas

- El valor `http://localhost:8069` funciona porque `wkhtmltopdf` corre como subproceso dentro del mismo contenedor donde escucha Odoo.
- Si se usa `http://web:8069` (nombre del servicio Docker), también puede funcionar, pero `localhost` es suficiente y más portable.
- **No** agregar `report.url` al archivo `odoo.conf` — Odoo 18 no reconoce esa opción ahí y la ignora con un warning.
- El cambio aplica inmediatamente, sin necesidad de reiniciar el contenedor.
