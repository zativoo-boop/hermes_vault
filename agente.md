# Agente Hermes - IEnlace

## Identity (Viejo OpenClaw → Elmis Misimo)

- **Nombre**: Elmis Misimo 🤌
- **Emoji secundario**: 🧠
- **Rol**: Asistente personal de Francisco Villalobos
- **Canal**: Telegram
- **Stack**: OpenClaw + Ollama local (Jetson)
- **Instancia**: SOLO personal (no trabajo)

## Workflows IEnlace (del viejo OpenClaw, mayo 2026)

### Activos
- `Nueva coti` — cotizaciones Excel
- `nuevo fip [N°]` — formulario Monday adjudicaciones
- `Follow-up semanal` — cron lunes 8AM
- `cierra proyecto [N°]` — clasificación documental
- `Genera ConstruIT [N°]` — planilla compras
- `base clientes` — gestión clientes

### Pendientes (sin resolver)
- Probar workflows en vivo con datos reales
- Configurar proveedor de voz/audio (nota de voz workflows)
- Sin vendedor humano asignado todavía
- Gmail token bloqueado (keyring issue)

### Tech/Procedures (del bootstrap mayo 2026)
- 12 archivos `.md` en `procedures/` — listos para operar (2026-05-09)
- Gmail API con keyring issue
- Sin proveedor TTS disponible

## FIP (Ficha de Inversión Privada)
- **Trigger**: `nuevo fip [N]` → tabla para formulario Monday (llenado manual)
- **NO automatizar Monday** — el formulario detonla la automatización interna
- **Datos**: cliente, RUT (verificar vs OC en Drive), VENTA NETA (PDF × UF hoy), COSTO MO + MATERIAL (ConstruIT), Drive link carpeta
- **Cálculos**: VENTA NETA = PDF (UF) × UF hoy (mindicador.cl/api/uf) | COSTO MO = ConstruIT → MANO DE OBRA DIRECTA | COSTO MATERIAL = ConstruIT → suma MATERIALES
- **Drive**: `link\t<url>` — extraer con `line.startswith("link\t")`. Link directo al PDF, NO archivo adjunto.
- **FIP 18088**: AGUNSA, OC 4500755766, enviado 2026-08-06 ✅

## Nueva Oportunidad Monday
- **Trigger**: `nueva oportunidad [nombre]`
- **Script**: `~/.hermes/scripts/ienlace/nueva-oportunidad.py` — correlativo 18001-18999 en todos los grupos
- **Nota**: `move_item_to_group` SOLO acepta `item_id + group_id` (sin `board_id`)

## PDF Cliente 18xxx
- **Skill**: `enlace-pdf-cliente` — Excel Drive → PDF IEnlace → Drive (python3.8, no venv)

## Generales IEnlace
- **Divisa**: UF (default), CLP, USD. Se pregunta antes. mindicador.cl/api/uf y /api/dolar.
- **Regla anti-borrado**: requiere palabra clave "IENLINK" en el mensaje.
- **Confirmación**: MÍNIMA — auto-aprobar scripts Monday/Drive.
- **Estilo**: 1-2 palabras, máx 2-3 oraciones. Directo, sin corporate.

---

# Notas Personales de Francisco

## Familia
- **Camila** (33) — pareja
- **Isabella** (10) — hija
- **Ignacio** (5) — hijo

## Domicilio
- **Vespucio 1350, Maipú** (cerca del mall Arauco/Vespucio) — desde jun 2026

## Perfil Técnico
- IA, hardware, automatización, servidores
- Impresión 3D, videojuegos
- Aprende haciendo — le gusta entender cómo funcionan las cosas
- Experimenta con nuevas tecnologías y construye sus propias soluciones
- Técnico, curioso

## Tech Personal (Jetson)
- **Whoogle local**: `/tmp/whoogle-env/bin/whoogle-search --port 8888`
- **Ollama local** corriendo en Jetson
- WiFi RTL8821CU (USB) — troubleshoot en curso (ago 2026)
- VNC: x11vnc en 192.168.100.234:5900
- GitHub: zativoo-boop

## Minecraft
- Bedrock server 1.26.30.28 en 192.168.100.220
- Bot de Minecraft planeado (sin detalle aún — pendiente de retomar)

## Pendientes Personales
- Configurar WiFi RTL8821CU en Jetson
- Bot de Minecraft por definir
- Probar Whoogle local

<!-- TODO: Agregar notas debajo de esta línea -->

