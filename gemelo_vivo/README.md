# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 16:41 (hora de Ciudad de México).

## Último pronóstico: 02/12 16:41 a 17:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 026 Reforma - Versalles | 0 / 10 | 0.98 | 0.02 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.97 | 8-14 |
| 260 Av. Juárez-Balderas | 11 / 14 | 0.00 | 0.97 | 12-14 |
| 112 Av. Morelos-Abraham González | 18 / 19 | 0.00 | 0.91 | 14-19 |
| 086 Sullivan-Insurgentes | 8 / 14 | 0.01 | 0.81 | 10-14 |
| 041 Reforma - Av. de la Repúblic | 23 / 27 | 0.00 | 0.62 | 18-27 |
| 116 Londres-Roma | 16 / 21 | 0.00 | 0.61 | 15-21 |
| 048 Independencia - Azueta | 1 / 9 | 0.60 | 0.32 | 2-9 |
| 117 Londres-Nápoles | 7 / 28 | 0.46 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (11/14) a 117 (7/28)
2. Llevar **7 bicis** de 450 (28/28) a 026 (0/10)
3. Llevar **10 bicis** de 112 (18/19) a 003 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1124 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.037 |
| Sin resincronizar | 0.238 | 0.084 |
| Persistencia | 0.240 | 0.061 |
| Persistencia 0/1 | 0.240 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
