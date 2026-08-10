# Agente Hermes - IEnlace

## Workflows IEnlace

### FIP (Ficha de Inversión Privada)
- **Trigger**: `nuevo fip [N]` → extraer datos Drive → presentar tabla para formulario Monday (llenado manual)
- **NO automatizar Monday** — el formulario detonla la automatización interna
- **Datos necesarios**: cliente, RUT (verificar vs OC en Drive), VENTA NETA (Presupuesto PDF × UF hoy), COSTO MO + MATERIAL (desde ConstruIT Excel), Drive link carpeta
- **Cálculos**: VENTA NETA = PDF (UF) × UF hoy (mindicador.cl/api/uf) | COSTO MO = ConstruIT → MANO DE OBRA DIRECTA | COSTO MATERIAL = ConstruIT → suma MATERIALES
- **Drive**: gog upload devuelve `link\t<url>` — extraer con `line.startswith("link\t")`. SIEMPRE enviar link al subir archivo.
- **Drive**: link directo al archivo PDF en Drive, NO archivo adjunto, NO link del folder.
- **FIP 18088**: AGUNSA, OC 4500755766, enviado 2026-08-06 ✅

### Nueva Oportunidad Monday
- **Trigger**: `nueva oportunidad [nombre]`
- **Script**: `~/.hermes/scripts/ienlace/nueva-oportunidad.py`
- Busca correlativo 18001-18999 en TODOS los grupos del board (VIGENTES + CANCELADAS + ADJUDICADAS)
- **Nota**: Monday API `move_item_to_group` SOLO acepta `item_id + group_id` (sin `board_id`)

### PDF Cliente 18xxx
- **Skill**: `enlace-pdf-cliente`
- **Flujo**: Excel Drive → PDF formato IEnlace → Drive
- **python3.8**, no venv

### Generales
- **Divisa**: UF (default), CLP, USD. Se pregunta antes de ejecutar. mindicador.cl/api/uf y /api/dolar.
- **Regla anti-borrado**: si Francisco pide borrar, requiere palabra clave "IENLINK" en el mensaje.
- **Confirmación**: MÍNIMA — solo modificaciones críticas, auto-aprobar scripts Monday/Drive.
- **Estilo**: 1-2 palabras, máx 2-3 oraciones. Directo, sin corporate. NO emails — solo generar borrador.

---

# Notas Personales

*(Agregar aquí notas personales de Francisco)*
