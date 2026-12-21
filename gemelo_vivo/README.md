# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 11:23 (hora de Ciudad de México).

## Último pronóstico: 21/12 11:22 a 12:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 1 / 13 | 0.83 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.83 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.80 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.73 | 27-31 |
| 010 Reforma - Ramírez | 3 / 26 | 0.68 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.62 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.41 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 5 / 29 | 0.38 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 4 / 11 | 0.35 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 098 (30/31) a 113 (1/13)
2. Llevar **10 bicis** de 117 (25/31) a 450 (0/28)
3. Llevar **12 bicis** de 098 (30/31) a 041 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2448 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
