# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 15:50 (hora de Ciudad de México).

## Último pronóstico: 18/12 15:50 a 16:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.97 | 27-32 |
| 026 Reforma - Versalles | 2 / 12 | 0.79 | 0.01 | 0-6 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.01 | 0.77 | 11-15 |
| 010 Reforma - Ramírez | 2 / 22 | 0.75 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.01 | 0.69 | 7-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.61 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 4 / 23 | 0.53 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 2 / 18 | 0.49 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.47 | 18-28 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.46 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (32/32) a 010 (2/22)
2. Llevar **7 bicis** de 086 (11/15) a 026 (2/12)
3. Llevar **7 bicis** de 118 (16/17) a 115 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2253 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
