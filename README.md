# Celebración 80 años de Papá

Página de ahorro familiar. Se publica con GitHub Pages.

## Cómo actualizar los pagos
Edita `pagos.json`. En `pagos` van las casillas pagadas con el formato `fila_mes`:

- Filas: `f0` Edwin, `f1` Sandra, `f2` Luis Carlos, `f3` Miguel, `f4` Freddy.
  Pagan aparte: `m0-2` Karilyn, `m0-3` Samuel, `m1-3` Mateo.
- Meses: `0` febrero, `1` marzo, ... `9` noviembre.

Ejemplo: Edwin y Sandra pagaron febrero:

```json
{ "actualizado": "2027-02-05", "pagos": ["f0_0", "f1_0"] }
```
