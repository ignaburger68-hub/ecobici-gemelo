# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 16:46 (hora de Ciudad de México).

## Último pronóstico: 17/12 16:46 a 17:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 28-32 |
| 048 Independencia - Azueta | 9 / 9 | 0.04 | 0.98 | 4-9 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.88 | 26-29 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.88 | 14-21 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.83 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 4 / 25 | 0.77 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 27 | 0.74 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 10 / 16 | 0.00 | 0.71 | 9-16 |
| 026 Reforma - Versalles | 3 / 15 | 0.53 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 3 / 16 | 0.52 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (32/32) a 115 (4/25)
2. Llevar **15 bicis** de 450 (28/29) a 010 (3/27)
3. Llevar **8 bicis** de 086 (10/16) a 020 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2185 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
