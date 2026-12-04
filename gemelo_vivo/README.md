# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 08:53 (hora de Ciudad de México).

## Último pronóstico: 04/12 08:52 a 09:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 086 Sullivan-Insurgentes | 0 / 15 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.99 | 0.00 | 0-1 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 31 | 0.90 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.76 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 3 / 30 | 0.67 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 15 | 0.56 | 0.03 | 1-10 |
| 259 Tómas Alva Edison-Ponciano A | 6 / 25 | 0.50 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 2 / 10 | 0.50 | 0.03 | 1-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (11/11) a 263 (1/26)
2. Llevar **10 bicis** de 117 (12/23) a 086 (0/15)
3. Llevar **9 bicis** de 118 (12/18) a 555 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1234 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.225 | 0.076 |
| Persistencia 0/1 | 0.225 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
