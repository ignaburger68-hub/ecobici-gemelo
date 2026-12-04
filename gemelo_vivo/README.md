# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 04/12 13:52 a 14:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.93 | 11-14 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.92 | 19-22 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.88 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.76 | 24-30 |
| 114 Lucerna-Abraham González | 16 / 17 | 0.00 | 0.75 | 11-17 |
| 116 Londres-Roma | 14 / 17 | 0.00 | 0.71 | 10-17 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.65 | 0.04 | 1-9 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.60 | 0.03 | 1-11 |
| 048 Independencia - Azueta | 5 / 8 | 0.18 | 0.54 | 1-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 119 (20/22) a 041 (1/29)
2. Llevar **8 bicis** de 026 (12/12) a 256 (3/20)
3. Llevar **9 bicis** de 113 (13/14) a 555 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1255 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.093 |
| Persistencia | 0.222 | 0.077 |
| Persistencia 0/1 | 0.222 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
