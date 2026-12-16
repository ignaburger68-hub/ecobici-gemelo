# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 08:35 (hora de Ciudad de México).

## Último pronóstico: 16/12 08:35 a 09:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 1.00 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.99 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 4 / 34 | 0.99 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (10/12) a 555 (4/34)
2. Llevar **16 bicis** de 115 (18/25) a 107-108 (7/56)
3. Llevar **20 bicis** de 098 (31/31) a 259 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2079 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
