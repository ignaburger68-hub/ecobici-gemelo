# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 09:22 (hora de Ciudad de México).

## Último pronóstico: 28/12 09:22 a 10:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.74 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 14 | 0.68 | 0.00 | 0-5 |
| 116 Londres-Roma | 2 / 21 | 0.63 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.57 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.55 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 30 | 0.48 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.25 | 25-30 |
| 041 Reforma - Av. de la Repúblic | 4 / 22 | 0.21 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 5 / 19 | 0.13 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (12/15) a 086 (0/17)
2. Llevar **10 bicis** de 098 (28/31) a 112 (1/22)
3. Llevar **8 bicis** de 010 (15/23) a 555 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2937 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
