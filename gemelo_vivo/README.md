# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 16:17 (hora de Ciudad de México).

## Último pronóstico: 17/12 16:17 a 17:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.01 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.86 | 4-9 |
| 029 Reforma - Bucareli | 29 / 30 | 0.00 | 0.80 | 23-30 |
| 008 Reforma - General Prim | 1 / 16 | 0.79 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 8 / 16 | 0.00 | 0.69 | 11-16 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.68 | 16-21 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.64 | 20-28 |
| 118 Liverpool-Dinamarca | 2 / 16 | 0.63 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 8 / 13 | 0.00 | 0.42 | 6-13 |
| 115 Roma-Dinamarca | 5 / 25 | 0.41 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 086 (8/16) a 085 (0/12)
2. Llevar **9 bicis** de 029 (29/30) a 008 (1/16)
3. Llevar **7 bicis** de 114 (19/21) a 118 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2183 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
