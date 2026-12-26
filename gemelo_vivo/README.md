# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 16:41 (hora de Ciudad de México).

## Último pronóstico: 26/12 16:41 a 17:41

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
| 115 Roma-Dinamarca | 0 / 24 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.76 | 15-21 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.71 | 17-22 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.65 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.64 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 16 | 0.62 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.49 | 0.00 | 0-9 |
| 450 Ramos Arizpe- Av México Teno | 3 / 28 | 0.42 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.33 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 26 / 30 | 0.00 | 0.21 | 22-29 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (20/21) a 115 (0/24)
2. Llevar **12 bicis** de 020 (21/22) a 041 (2/31)
3. Llevar **13 bicis** de 098 (26/30) a 555 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2825 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
