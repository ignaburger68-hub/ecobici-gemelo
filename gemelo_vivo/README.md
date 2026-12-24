# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 18:14 (hora de Ciudad de México).

## Último pronóstico: 23/12 18:14 a 19:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 0 / 30 | 0.98 | 0.00 | 0-6 |
| 116 Londres-Roma | 1 / 23 | 0.89 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.88 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.88 | 21-26 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.87 | 31-33 |
| 555 Ribera de San Cosme - Insurg | 20 / 31 | 0.00 | 0.85 | 25-31 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.80 | 0.02 | 6-22 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.80 | 9-17 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.77 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (20/31) a 116 (1/23)
2. Llevar **14 bicis** de 029 (29/33) a 118 (2/18)
3. Llevar **13 bicis** de 270 (18/31) a 112 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2619 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
