# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 08:21 (hora de Ciudad de México).

## Último pronóstico: 16/12 08:21 a 09:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 1.00 | 10-12 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 1.00 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 31 | 1.00 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 20 | 0.98 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.96 | 25-31 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.95 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 16 | 0.95 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (12/12) a 555 (0/33)
2. Llevar **13 bicis** de 118 (17/18) a 450 (1/30)
3. Llevar **19 bicis** de 098 (31/31) a 259 (5/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2078 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
