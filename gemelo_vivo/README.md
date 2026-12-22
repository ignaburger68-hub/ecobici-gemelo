# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 08:51 (hora de Ciudad de México).

## Último pronóstico: 22/12 08:51 a 09:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.97 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.74 | 0.00 | 0-7 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.72 | 19-23 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.64 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.63 | 6-11 |
| 555 Ribera de San Cosme - Insurg | 6 / 32 | 0.53 | 0.00 | 1-10 |
| 113 General Prim-Versalles | 7 / 14 | 0.00 | 0.36 | 7-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (15/15) a 086 (0/16)
2. Llevar **13 bicis** de 116 (21/23) a 256 (0/21)
3. Llevar **5 bicis** de 048 (10/11) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2508 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.049 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
