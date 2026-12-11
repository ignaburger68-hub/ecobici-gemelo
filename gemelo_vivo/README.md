# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 10:38 (hora de Ciudad de México).

## Último pronóstico: 11/12 10:38 a 11:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 22 / 22 | 0.00 | 1.00 | 17-22 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.88 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.86 | 16-22 |
| 026 Reforma - Versalles | 11 / 12 | 0.01 | 0.84 | 5-12 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.76 | 20-26 |
| 010 Reforma - Ramírez | 16 / 19 | 0.00 | 0.74 | 11-19 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.70 | 14-19 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.68 | 26-30 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.60 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 116 (22/22) a 041 (1/31)
2. Llevar **8 bicis** de 113 (15/15) a 260 (4/19)
3. Llevar **9 bicis** de 114 (21/22) a 020 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1744 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.206 | 0.096 |
| Persistencia | 0.204 | 0.087 |
| Persistencia 0/1 | 0.204 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
