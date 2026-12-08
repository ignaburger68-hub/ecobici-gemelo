# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 11:03 (hora de Ciudad de México).

## Último pronóstico: 08/12 11:03 a 12:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 1.00 | 26-31 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.99 | 29-34 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 9-14 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.98 | 20-25 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (20/20) a 256 (0/20)
2. Llevar **15 bicis** de 031 (34/34) a 259 (0/23)
3. Llevar **18 bicis** de 117 (31/31) a 255 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1531 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.214 | 0.080 |
| Persistencia 0/1 | 0.214 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
