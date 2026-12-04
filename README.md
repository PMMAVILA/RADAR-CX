# RADAR CX · Corte automático de Oportunidades → WhatsApp

Ejecutable portable para Windows que, cada vez que llega el correo **"OPORTUNIDADES DE MIGRACION - FULL CLARO / PREMIUM - MDY - AAAAMMDD Corte HH"**:

1. lo toma de **Thunderbird** (o por IMAP) y extrae el Excel adjunto;
2. calcula los mismos indicadores del dashboard de Excel del área;
3. arma el corte (texto e imágenes) y lo envía por **WhatsApp** (Cloud API oficial de Meta).

No necesita Python, instalación ni permisos de administrador.

> Todas las capturas usan **datos inventados** (`prueba_simulada.py`).

## Capturas

| Mensaje que llega por WhatsApp | Imagen 1 · Resumen | Imagen 2 · Ranking y motivos |
|:---:|:---:|:---:|
| <img src="docs/capturas/mensaje_whatsapp.png" width="260"> | <img src="docs/capturas/corte_resumen.png" width="260"> | <img src="docs/capturas/corte_ranking.png" width="260"> |

Ejecución en modo prueba:

<img src="docs/capturas/consola.png" width="720">

Texto completo de ejemplo: [`docs/capturas/ejemplo_corte.txt`](docs/capturas/ejemplo_corte.txt)

## Qué incluye el corte

| Sección | Detalle |
|---|---|
| **Acumulado del mes** | Por campaña (Full Claro Black, Clientes Premium) y total: interacciones, cumplidas, desperdiciadas, **% de aprovechamiento** y variación contra el mes anterior |
| **Hoy hasta la hora del corte** | Lo mismo, comparado con **ayer a la misma hora** |
| **Top 5 cumplidas / Top 5 desperdicio** | Por campaña, con el % de aprovechamiento de cada asesor |
| **Motivos de desperdicio** | Por clase de gestión, con cantidad y % |
| **Imágenes** | Tarjetas de KPIs, % diario por campaña, oportunidades por día, rankings y motivos |

`% aprovechamiento = cumplidas / (cumplidas + desperdiciadas)`. Los cálculos se validaron contra el dashboard de Excel y contra la tabla que trae el cuerpo del correo.

## Descargar el ejecutable

- **Versión estable (recomendado):** en **[Releases](../../releases)**, descarga `CorteOportunidades-windows-x64.zip` de la última versión. Estas descargas no vencen.
- **Última compilación:** **Actions → "Build portable Windows" → última ejecución → Artifacts → `CorteOportunidades-Windows`**. Requiere iniciar sesión en GitHub y GitHub la borra a los 90 días.

### Publicar una nueva versión

1. Sube `__version__` en `reporte.py` (por ejemplo, `1.0.1`) y haz push a `main`.
2. En GitHub: **Releases → Draft a new release → Choose a tag** → escribe `v1.0.1` → *Create new tag on publish* → **Publish release**.
3. En unos 4 minutos, GitHub Actions compila el `.exe`, lo prueba y adjunta el `.zip` a esa versión.

También se publica si alguien sube una etiqueta `v*` con git.

Descomprime `CorteOportunidades-windows-x64.zip` en la PC donde está Thunderbird:

```
CorteOportunidades/
├── CorteOportunidades.exe
├── config.yaml          ← tu configuración (Bloc de notas)
├── credenciales.env     ← token de WhatsApp
├── personal/            ← aquí va el dashboard (se lee la hoja CRUCE: código → nombre y campaña)
└── LEEME.txt            ← instrucciones paso a paso
```

## Uso

```bat
CorteOportunidades.exe --prueba                  :: arma el corte sin enviar nada
CorteOportunidades.exe                           :: busca el último correo y envía
CorteOportunidades.exe --programar 30            :: tarea de Windows cada 30 min (sin administrador)
CorteOportunidades.exe --desprogramar
CorteOportunidades.exe --eml correo.eml --prueba :: probar con un correo guardado
CorteOportunidades.exe --archivo OPORTUNIDADES_FC_PREMIUM_MDY_20261118_14.xlsx --prueba
CorteOportunidades.exe --reenviar                :: volver a enviar el último corte
CorteOportunidades.exe --autoprueba              :: verificar el programa con datos inventados
```

- Si un corte ya se envió, no se repite (`procesados.json`). Por eso es seguro programarlo cada 30 minutos.
- Todo lo que genera queda junto al `.exe`: `salida/`, `historial.csv` (para comparar con el mes anterior, sin datos de clientes) y `log.txt`.

## Configuración

### 1. Correo: desde Thunderbird (recomendado)

En Thunderbird: *Configuración de cuentas → Configuración del servidor → **Directorio local***. Copia esa ruta en `config.yaml` → `thunderbird_carpeta`, agregando `/INBOX` al final (si la cuenta es POP, `/Inbox`). Si una regla mueve los correos a una subcarpeta, usa `INBOX.sbd/NombreSubcarpeta`. Usa `/` en lugar de `\`.

Si la cuenta es IMAP, deja marcada la opción *Sincronización y almacenamiento → Mantener los mensajes en este equipo* (viene marcada por defecto). También puedes usar `origen: imap` con `servidor_imap`, `usuario` y `CORREO_PASSWORD` en `credenciales.env`.

### 2. Planilla de personal

Copia tu `Dashboard_OPORTUNIDADES…xlsx` en `personal/`. Solo se lee la hoja `CRUCE` (`CODIGO`, `NOMBRE`, `POSICION`).

### 3. WhatsApp (Meta Cloud API)

1. En <https://developers.facebook.com>: *Crear app* → tipo *Empresa* → producto **WhatsApp**.
2. Copia el **Phone number ID** en `config.yaml` y el token en `credenciales.env` (`WHATSAPP_TOKEN=`).
3. **Regla de 24 h**: el texto y las imágenes (`modo: texto`) solo llegan si el destinatario escribió en las últimas 24 h. Para iniciar la conversación tú, crea una **plantilla** de categoría *Utilidad* con la variable `{{1}}` y usa `modo: plantilla`.
4. La API no envía a grupos, solo a números individuales.

## Desarrollo

```bash
pip install -r requirements.txt
python prueba_simulada.py          # prueba de punta a punta (IMAP, Thunderbird y WhatsApp simulados)
python reporte.py --prueba         # con config.yaml real, sin enviar
pip install pyinstaller && python build_exe.py   # genera dist/CorteOportunidades/ y el .zip
```

PyInstaller no compila de forma cruzada: el `.exe` de Windows lo genera GitHub Actions (`.github/workflows/build.yml`) en `windows-latest`. Esa compilación ejecuta la autoprueba del `.exe` sin Python antes de publicar.

Para desarrollar con **Claude Code**, la guía del proyecto (arquitectura, reglas de negocio, requisitos del portable y privacidad) está en [`CLAUDE.md`](CLAUDE.md).

| Archivo | Para qué |
|---|---|
| `reporte.py` | CLI y flujo principal: correo → corte → WhatsApp; punto de entrada del `.exe` |
| `oportunidades.py` | Cálculos: KPIs, rankings, motivos, historial y texto del mensaje |
| `graficos.py` | Imágenes PNG del corte |
| `prueba_simulada.py` | Prueba completa con datos inventados |
| `build_exe.py` | Empaquetado portable con PyInstaller |
| `config.ejemplo.yaml` | Plantilla de configuración |
| `LEEME.txt` | Instrucciones para el usuario final (van en el `.zip`) |

## Privacidad

Los Excel reales contienen datos de asesores y clientes. **Nunca** subas al repositorio Excel, `.eml`, `config.yaml`, `credenciales.env`, `historial.csv`, `log.txt`, `salida/` ni `personal/`: ya están en `.gitignore`.
