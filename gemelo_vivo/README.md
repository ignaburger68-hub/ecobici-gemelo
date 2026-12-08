# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 11:32 (hora de Ciudad de México).

## Último pronóstico: 08/12 11:32 a 12:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 20-23 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.99 | 18-21 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 24 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.97 | 28-34 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.97 | 16-20 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.89 | 9-13 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 116 (21/21) a 041 (0/31)
2. Llevar **13 bicis** de 114 (23/23) a 256 (1/20)
3. Llevar **10 bicis** de 113 (14/14) a 270 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1533 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
