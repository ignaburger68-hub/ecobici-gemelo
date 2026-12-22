# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 12:12 (hora de Ciudad de México).

## Último pronóstico: 22/12 12:12 a 13:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.88 | 9-13 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.78 | 19-23 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.65 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.52 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.46 | 23-30 |
| 114 Lucerna-Abraham González | 19 / 22 | 0.00 | 0.43 | 17-22 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/13) a 086 (0/16)
2. Llevar **13 bicis** de 116 (21/23) a 256 (0/21)
3. Llevar **7 bicis** de 026 (13/13) a 260 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2522 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
