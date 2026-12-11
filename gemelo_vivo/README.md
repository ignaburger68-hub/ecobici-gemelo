# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 17:35 (hora de Ciudad de México).

## Último pronóstico: 11/12 17:35 a 18:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 18-21 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 0.99 | 4-8 |
| 086 Sullivan-Insurgentes | 10 / 11 | 0.04 | 0.95 | 3-10 |
| 115 Roma-Dinamarca | 2 / 24 | 0.93 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.93 | 26-30 |
| 008 Reforma - General Prim | 1 / 15 | 0.74 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 21 / 23 | 0.00 | 0.63 | 16-23 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 26 | 0.00 | 0.62 | 21-26 |
| 113 General Prim-Versalles | 12 / 14 | 0.05 | 0.56 | 2-12 |
| 116 Londres-Roma | 15 / 21 | 0.00 | 0.50 | 11-21 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (21/21) a 115 (2/24)
2. Llevar **8 bicis** de 086 (10/11) a 008 (1/15)
3. Llevar **14 bicis** de 098 (29/30) a 117 (9/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1773 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.203 | 0.096 |
| Persistencia | 0.201 | 0.087 |
| Persistencia 0/1 | 0.201 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
