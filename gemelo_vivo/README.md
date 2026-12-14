# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 18:31 (hora de Ciudad de México).

## Último pronóstico: 13/12 18:30 a 19:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.99 | 25-30 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.98 | 4-8 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.94 | 23-31 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.94 | 22-28 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.82 | 26-30 |
| 020 Reforma- Río Támesis | 15 / 17 | 0.00 | 0.79 | 12-17 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.64 | 21-25 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (30/30) a 085 (0/14)
2. Llevar **8 bicis** de 029 (27/28) a 008 (1/16)
3. Llevar **10 bicis** de 020 (15/17) a 255 (4/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1908 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
