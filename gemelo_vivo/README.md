# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 16:55 (hora de Ciudad de México).

## Último pronóstico: 26/12 16:55 a 17:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.71 | 17-22 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.63 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.59 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 22 | 0.53 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.34 | 13-20 |
| 026 Reforma - Versalles | 10 / 13 | 0.00 | 0.23 | 7-13 |
| 450 Ramos Arizpe- Av México Teno | 5 / 29 | 0.22 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 25 | 0.00 | 0.21 | 19-25 |
| 555 Ribera de San Cosme - Insurg | 6 / 35 | 0.17 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (21/22) a 008 (0/16)
2. Llevar **8 bicis** de 260 (17/20) a 041 (2/31)
3. Llevar **9 bicis** de 259 (21/25) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2826 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
