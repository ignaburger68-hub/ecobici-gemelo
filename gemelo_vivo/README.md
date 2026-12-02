# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 16:27 (hora de Ciudad de México).

## Último pronóstico: 02/12 16:27 a 17:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 107-108 Tolsa-Balderas | 8 / 8 | 0.04 | 0.99 | 3-8 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.97 | 8-14 |
| 048 Independencia - Azueta | 0 / 9 | 0.95 | 0.14 | 1-8 |
| 260 Av. Juárez-Balderas | 11 / 14 | 0.00 | 0.92 | 11-14 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.90 | 25-28 |
| 026 Reforma - Versalles | 1 / 11 | 0.79 | 0.02 | 0-6 |
| 116 Londres-Roma | 17 / 21 | 0.00 | 0.60 | 15-21 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.01 | 0.57 | 5-12 |
| 119 Turín-Abraham González | 12 / 18 | 0.00 | 0.57 | 10-18 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (11/14) a 117 (9/27)
2. Llevar **7 bicis** de 112 (19/19) a 026 (1/11)
3. Llevar **6 bicis** de 107-108 (8/8) a 003 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1123 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.037 |
| Sin resincronizar | 0.238 | 0.083 |
| Persistencia | 0.240 | 0.061 |
| Persistencia 0/1 | 0.240 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
