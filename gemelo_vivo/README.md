# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 07:41 (hora de Ciudad de México).

## Último pronóstico: 28/12 07:41 a 08:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.89 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.87 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.77 | 9-13 |
| 085 Rosas Moreno - Sullivan | 3 / 10 | 0.71 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.71 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 24 | 0.54 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 20 | 0.54 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 8 / 29 | 0.46 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 5 / 17 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 026 (12/13) a 086 (2/15)
2. Llevar **14 bicis** de 098 (29/31) a 256 (2/21)
3. Llevar **14 bicis** de 107-108 (34/54) a 555 (8/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2930 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
