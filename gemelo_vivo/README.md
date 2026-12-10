# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 19:54 (hora de Ciudad de México).

## Último pronóstico: 09/12 19:54 a 20:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 27-34 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.93 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.90 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.72 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 11 | 0.01 | 0.62 | 5-11 |
| 008 Reforma - General Prim | 2 / 17 | 0.62 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.59 | 7-14 |
| 117 Londres-Nápoles | 4 / 30 | 0.46 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 003 (1/30)
2. Llevar **11 bicis** de 086 (14/14) a 020 (1/20)
3. Llevar **15 bicis** de 029 (34/34) a 117 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1640 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
