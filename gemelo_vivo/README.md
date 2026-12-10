# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 10:37 (hora de Ciudad de México).

## Último pronóstico: 10/12 10:37 a 11:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 18-23 |
| 010 Reforma - Ramírez | 26 / 26 | 0.00 | 0.99 | 20-26 |
| 260 Av. Juárez-Balderas | 0 / 21 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-6 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.97 | 19-23 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.97 | 26-31 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.96 | 0.01 | 0-6 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.91 | 23-28 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (22/23) a 260 (0/21)
2. Llevar **15 bicis** de 010 (26/26) a 041 (0/31)
3. Llevar **7 bicis** de 114 (23/23) a 048 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1673 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
