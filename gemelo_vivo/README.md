# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 20:49 (hora de Ciudad de México).

## Último pronóstico: 07/12 20:49 a 21:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.83** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 7-10 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.96 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.82 | 29-34 |
| 117 Londres-Nápoles | 1 / 29 | 0.68 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.42 | 24-30 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.42 | 0.00 | 1-10 |
| 255 José Rosas Moreno-Guillermo  | 27 / 33 | 0.00 | 0.35 | 25-33 |
| 029 Reforma - Bucareli | 24 / 31 | 0.00 | 0.34 | 21-31 |
| 010 Reforma - Ramírez | 7 / 26 | 0.32 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 048 (10/10) a 020 (0/17)
2. Llevar **10 bicis** de 555 (33/34) a 012 (0/15)
3. Llevar **13 bicis** de 029 (24/31) a 117 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1500 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.216 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
