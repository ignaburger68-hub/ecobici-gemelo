# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 19:56 (hora de Ciudad de México).

## Último pronóstico: 13/12 19:56 a 20:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 24-31 |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.98 | 22-28 |
| 026 Reforma - Versalles | 10 / 11 | 0.01 | 0.90 | 6-11 |
| 450 Ramos Arizpe- Av México Teno | 30 / 31 | 0.00 | 0.80 | 27-31 |
| 048 Independencia - Azueta | 7 / 8 | 0.03 | 0.75 | 3-8 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.67 | 22-25 |
| 020 Reforma- Río Támesis | 14 / 17 | 0.00 | 0.63 | 10-17 |
| 260 Av. Juárez-Balderas | 2 / 17 | 0.40 | 0.02 | 1-11 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.34 | 9-15 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (28/28) a 255 (5/33)
2. Llevar **18 bicis** de 555 (30/30) a 107-108 (18/54)
3. Llevar **6 bicis** de 270 (31/31) a 260 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1914 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
