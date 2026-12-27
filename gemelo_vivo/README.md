# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 14:21 (hora de Ciudad de México).

## Último pronóstico: 27/12 14:21 a 15:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.93** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 17-21 |
| 270 De la República-Ponciano Arr | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 29-33 |
| 041 Reforma - Av. de la Repúblic | 24 / 25 | 0.00 | 0.93 | 19-25 |
| 008 Reforma - General Prim | 1 / 16 | 0.73 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.64 | 9-14 |
| 450 Ramos Arizpe- Av México Teno | 26 / 30 | 0.00 | 0.62 | 24-30 |
| 020 Reforma- Río Támesis | 14 / 17 | 0.00 | 0.61 | 11-17 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 270 (28/28) a 263 (2/29)
2. Llevar **11 bicis** de 029 (33/33) a 008 (1/16)
3. Llevar **13 bicis** de 098 (30/30) a 003 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2886 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
