# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 17:24 (hora de Ciudad de México).

## Último pronóstico: 26/12 17:24 a 18:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.95** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.70 | 10-15 |
| 115 Roma-Dinamarca | 1 / 23 | 0.70 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 3 / 30 | 0.60 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 17 | 0.58 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.48 | 5-11 |
| 020 Reforma- Río Támesis | 19 / 21 | 0.00 | 0.46 | 14-21 |
| 010 Reforma - Ramírez | 3 / 24 | 0.43 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 34 | 0.41 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.29 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 4 / 27 | 0.27 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (14/15) a 115 (1/23)
2. Llevar **9 bicis** de 020 (19/21) a 450 (3/30)
3. Llevar **5 bicis** de 048 (9/11) a 555 (4/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2828 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
