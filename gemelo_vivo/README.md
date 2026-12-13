# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 17:18 (hora de Ciudad de México).

## Último pronóstico: 13/12 17:18 a 18:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.96 | 21-30 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.96 | 20-28 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.94 | 24-31 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.93 | 18-30 |
| 008 Reforma - General Prim | 1 / 17 | 0.79 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 8 | 0.04 | 0.74 | 3-8 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.61 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 25 | 0.00 | 0.55 | 20-25 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.50 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (30/30) a 008 (1/17)
2. Llevar **9 bicis** de 116 (20/20) a 118 (1/16)
3. Llevar **7 bicis** de 029 (28/28) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1903 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
