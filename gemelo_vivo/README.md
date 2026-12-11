# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 17:50 (hora de Ciudad de México).

## Último pronóstico: 11/12 17:49 a 18:49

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
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.08 | 0.99 | 2-12 |
| 048 Independencia - Azueta | 8 / 8 | 0.03 | 0.98 | 4-8 |
| 115 Roma-Dinamarca | 1 / 23 | 0.92 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.89 | 26-30 |
| 113 General Prim-Versalles | 13 / 14 | 0.07 | 0.82 | 3-13 |
| 010 Reforma - Ramírez | 1 / 25 | 0.81 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 1 / 14 | 0.80 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.76 | 15-22 |
| 112 Av. Morelos-Abraham González | 21 / 23 | 0.00 | 0.67 | 17-23 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (21/21) a 115 (1/23)
2. Llevar **9 bicis** de 086 (12/12) a 117 (5/31)
3. Llevar **12 bicis** de 098 (29/30) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1774 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
