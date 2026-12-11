# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 16:53 (hora de Ciudad de México).

## Último pronóstico: 11/12 16:53 a 17:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 20-21 |
| 048 Independencia - Azueta | 8 / 8 | 0.03 | 0.99 | 4-8 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.96 | 9-14 |
| 086 Sullivan-Insurgentes | 8 / 12 | 0.00 | 0.94 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.82 | 0.00 | 1-12 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.78 | 26-30 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.68 | 13-19 |
| 026 Reforma - Versalles | 9 / 12 | 0.01 | 0.65 | 5-12 |
| 116 Londres-Roma | 17 / 21 | 0.00 | 0.64 | 16-21 |
| 115 Roma-Dinamarca | 6 / 25 | 0.47 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (21/21) a 041 (1/29)
2. Llevar **8 bicis** de 086 (8/12) a 115 (6/25)
3. Llevar **9 bicis** de 113 (13/14) a 003 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1770 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.203 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
