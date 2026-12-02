# Guía para Colombia: OpenContext sobre datos.gov.co

**Autor:** Fernando Barraza Alvarado · diciembre de 2026

Aporte a título personal, a partir de una prueba local con OpenContext sobre
el portal nacional de datos abiertos. No es documentación oficial del proyecto
ni de ninguna entidad.

> **English summary.** How to point OpenContext at Colombia's national open
> data portal (`www.datos.gov.co`, Socrata). The portal requires an App Token
> for row queries, and this guide explains where to get one. It also lists
> pitfalls found when querying public procurement data (SECOP II).
> Contributed by Fernando Barraza Alvarado, in a personal capacity.

El portal nacional de datos abiertos de Colombia, `www.datos.gov.co`, funciona
sobre Socrata. OpenContext se conecta con el plugin `socrata` que ya viene
incluido, sin escribir código. Cualquier entidad que publique en ese portal
queda consultable desde un asistente de IA.

## 1. Configuración

Copie `config-example.yaml` como `config.yaml` y deje activo solo este plugin:

```yaml
server_name: "Datos Abiertos Colombia MCP"
description: "Acceso de solo lectura a datos.gov.co"
organization: "Su entidad"

plugins:
  socrata:
    enabled: true
    base_url: "https://www.datos.gov.co"
    portal_url: "https://www.datos.gov.co"
    city_name: "Colombia"
    timeout: 30
    app_token: "SU_TOKEN_DE_APLICACION"
```

`config.yaml` está excluido de Git, así que el token no se sube al repositorio.

## 2. El token de aplicación es obligatorio

En `datos.gov.co`, buscar conjuntos y leer sus columnas funciona sin
credenciales. Consultar filas no: sin token, el portal responde

```
HTTP 403: This request must be authenticated or have an application token
```

Las herramientas afectadas son `socrata__query_dataset` y
`socrata__execute_sql`. Si las dos primeras pruebas funcionan y las consultas
fallan, falta el token.

Para obtenerlo, que es gratuito:

1. Cree una cuenta o inicie sesión en `www.datos.gov.co`.
2. En el menú de su usuario, abra **Configuración del programador**.
3. En la sección **Tokens de la aplicación**, use **Crear una nueva aplicación
   para el token**. Solo son obligatorios el nombre y la descripción.
4. Copie el valor de la columna **Token de la aplicación**.

No use la sección **Claves API** ni el **Token secreto**: el plugin envía
únicamente el token de aplicación.

## 3. Probar el servidor

```bash
uv sync --extra cli
uv run opencontext serve
```

En otra terminal, compruebe que el servidor llega al portal con una búsqueda
real:

```bash
curl -s -X POST http://localhost:8000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"socrata__search_datasets","arguments":{"query":"educación","limit":3}}}'
```

La respuesta debe traer tres conjuntos de datos, cada uno con su identificador
de la forma `xxxx-xxxx`.

### Conectarlo a Claude

Un conector personalizado de Claude se conecta desde la nube de Anthropic, no
desde su equipo, así que no puede llegar a `localhost`. Para probar un servidor
local hace falta darle una dirección pública temporal con un túnel:

```bash
cloudflared tunnel --url http://localhost:8000
```

El comando imprime una dirección de la forma `https://....trycloudflare.com`.
En Claude, agregue un conector personalizado con esa dirección seguida de
`/mcp` y la opción sin inicio de sesión.

Tenga en cuenta que:

- La dirección cambia cada vez que se reinicia el túnel, y hay que actualizar
  el conector.
- Mientras el túnel esté abierto, cualquiera que conozca la dirección puede
  usar el servidor. Ciérrelo al terminar.
- La llamada al portal sale de su equipo, con su token. El modelo solo decide
  qué herramienta usar.

Para un servicio abierto al público vea [Deployment](DEPLOYMENT.md).

## 4. Cómo preguntar

El servidor expone el portal completo, con miles de conjuntos. Las respuestas
mejoran cuando la pregunta indica:

- **El conjunto de datos**, por nombre o por identificador.
- **La entidad**, con su nombre completo.
- **El periodo** y a qué fecha se refiere (firma, inicio, corte).
- **Un desglose y un conteo**, para poder revisar el total.
- **La fuente, la fecha de los datos y lo que no está incluido.**

Ejemplo:

```
Usando los datos públicos de datos.gov.co, quiero saber <qué> de <entidad,
con nombre completo> en <año>.

Dime el total y cuántos registros lo componen, cómo se reparte por <categoría>
y los cinco registros más grandes.

Explícalo en lenguaje sencillo. Al final dime de dónde salieron los datos,
qué fecha tienen y qué cosas no están incluidas en la cifra.
```

## 5. Contratación pública (SECOP II): lo que hay que saber

El conjunto **SECOP II - Contratos Electrónicos** (`jbjy-vk9h`), de Colombia
Compra Eficiente, es uno de los más consultados y uno de los más fáciles de
leer mal. En las pruebas se encontró lo siguiente:

- **Buscar la entidad por nombre falla.** Un filtro por texto trae entidades
  ajenas que comparten parte del nombre y deja por fuera dependencias
  registradas con otra redacción. Los nombres no son uniformes.
- **Use identificadores.** `nit_entidad` agrupa a toda la entidad y puede
  incluir organismos con el mismo NIT. `codigo_entidad` distingue cada
  dependencia registrada en SECOP II.
- **El valor del contrato no es lo pagado.** `valor_del_contrato` es lo
  pactado. En los registros revisados, `valor_pagado` estaba en cero;
  verifíquelo antes de usar ese campo.
- **Hay registros sin fecha de firma.** Quedan fuera de cualquier filtro por
  año y pueden sumar valores altos.
- **El estado importa.** El total mezcla contratos en ejecución, modificados,
  suspendidos, aprobados, terminados y cedidos. Pida siempre el desglose.
- **No todo es gasto.** Los comodatos son préstamos de bienes, y el valor de
  un convenio puede incluir el aporte del aliado.
- **Cobertura.** El conjunto no incluye SECOP I ni la Tienda Virtual del
  Estado Colombiano.

Dos asistentes pueden llegar al mismo total y diferir en una cifra secundaria
según cómo clasifiquen los registros. Para un servicio dirigido a la
ciudadanía conviene un plugin propio con herramientas cerradas y definiciones
fijas; vea [Custom Plugins](CUSTOM_PLUGINS.md).
