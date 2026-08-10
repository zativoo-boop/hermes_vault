# Agente Hermes - IEnlace

## Workflows IEnlace

### FIP (Ficha de Inversión Privada)
- **Trigger**: `nuevo fip [N]` → tabla para formulario Monday (llenado manual)
- **NO automatizar Monday** — el formulario detonla la automatización interna
- **Datos**: cliente, RUT (verificar vs OC en Drive), VENTA NETA (PDF × UF hoy), COSTO MO + MATERIAL (ConstruIT), Drive link carpeta
- **Cálculos**: VENTA NETA = PDF (UF) × UF hoy (mindicador.cl/api/uf) | COSTO MO = ConstruIT → MANO DE OBRA DIRECTA | COSTO MATERIAL = ConstruIT → suma MATERIALES
- **Drive**: `link\t<url>` — extraer con `line.startswith("link\t")`. Link directo al PDF, NO archivo adjunto.
- **FIP 18088**: AGUNSA, OC 4500755766, enviado 2026-08-06 ✅

### Nueva Oportunidad Monday
- **Trigger**: `nueva oportunidad [nombre]`
- **Script**: `~/.hermes/scripts/ienlace/nueva-oportunidad.py` — correlativo 18001-18999 en todos los grupos
- **Nota**: `move_item_to_group` SOLO acepta `item_id + group_id` (sin `board_id`)

### PDF Cliente 18xxx
- **Skill**: `enlace-pdf-cliente` — Excel Drive → PDF IEnlace → Drive (python3.8, no venv)

### Generales
- **Divisa**: UF (default), CLP, USD. Se pregunta antes. mindicador.cl/api/uf y /api/dolar.
- **Regla anti-borrado**: requiere palabra clave "IENLINK" en el mensaje.
- **Confirmación**: MÍNIMA — auto-aprobar scripts Monday/Drive.
- **Estilo**: 1-2 palabras, máx 2-3 oraciones. Directo, sin corporate.

---

# Notas Personales de Francisco

<!-- TODO: Agregar notas debajo de esta línea -->

