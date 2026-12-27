# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 21:56 (hora de Ciudad de México).

## Último pronóstico: 26/12 21:56 a 22:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 32-34 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.83 | 30-31 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.68 | 19-23 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.27 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.26 | 11-16 |
| 113 General Prim-Versalles | 12 / 15 | 0.00 | 0.17 | 11-15 |
| 008 Reforma - General Prim | 4 / 17 | 0.05 | 0.00 | 2-7 |
| 085 Rosas Moreno - Sullivan | 9 / 14 | 0.00 | 0.04 | 8-12 |
| 048 Independencia - Azueta | 6 / 11 | 0.00 | 0.04 | 5-9 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.03 | 10-13 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (34/34) a 114 (1/23)
2. Llevar **11 bicis** de 098 (30/31) a 555 (5/35)
3. Llevar **6 bicis** de 116 (22/23) a 008 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2847 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
