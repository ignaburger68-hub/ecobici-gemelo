# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 16:24 (hora de Ciudad de México).

## Último pronóstico: 11/12 16:24 a 17:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.0 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 26-30 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 8 / 8 | 0.10 | 0.98 | 2-8 |
| 008 Reforma - General Prim | 0 / 14 | 0.95 | 0.03 | 0-9 |
| 086 Sullivan-Insurgentes | 6 / 11 | 0.01 | 0.92 | 6-11 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.83 | 17-21 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.76 | 14-21 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.61 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 4 / 26 | 0.46 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 085 (0/15)
2. Llevar **11 bicis** de 260 (19/21) a 010 (4/26)
3. Llevar **12 bicis** de 098 (30/30) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1768 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
