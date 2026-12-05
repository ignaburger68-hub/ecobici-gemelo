# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 22:28 (hora de Ciudad de México).

## Último pronóstico: 04/12 22:28 a 23:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 1 / 28 | 0.95 | 0.00 | 0-1 |
| 115 Roma-Dinamarca | 1 / 27 | 0.87 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 1 / 16 | 0.74 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.65 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 3 / 14 | 0.64 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.01 | 0.53 | 7-15 |
| 029 Reforma - Bucareli | 3 / 33 | 0.48 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.44 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 119 (22/25) a 010 (0/26)
2. Llevar **14 bicis** de 098 (27/30) a 117 (1/28)
3. Llevar **5 bicis** de 086 (13/15) a 115 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1291 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.096 |
| Persistencia | 0.220 | 0.080 |
| Persistencia 0/1 | 0.220 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
