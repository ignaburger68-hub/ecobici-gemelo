# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 11:46 (hora de Ciudad de México).

## Último pronóstico: 08/12 11:46 a 12:46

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
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 16 / 16 | 0.00 | 0.98 | 8-15 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.98 | 16-20 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.91 | 18-22 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.90 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.88 | 0.00 | 0-4 |
| 116 Londres-Roma | 18 / 21 | 0.00 | 0.81 | 16-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.78 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.77 | 9-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (18/21) a 256 (1/19)
2. Llevar **8 bicis** de 118 (16/16) a 263 (0/29)
3. Llevar **14 bicis** de 114 (21/22) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1534 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
