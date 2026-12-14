# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 18:59 (hora de Ciudad de México).

## Último pronóstico: 13/12 18:59 a 19:59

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
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 27-31 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.97 | 15-20 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.97 | 25-30 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.96 | 25-31 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.92 | 22-28 |
| 020 Reforma- Río Támesis | 14 / 17 | 0.00 | 0.75 | 12-17 |
| 048 Independencia - Azueta | 6 / 8 | 0.03 | 0.66 | 3-8 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.61 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 17 / 24 | 0.00 | 0.61 | 16-24 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.61 | 22-25 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (30/30) a 085 (1/14)
2. Llevar **15 bicis** de 029 (27/28) a 107-108 (21/54)
3. Llevar **6 bicis** de 270 (31/31) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1910 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
