# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 20:59 (hora de Ciudad de México).

## Último pronóstico: 26/12 20:59 a 21:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.0 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.95** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.97 | 30-34 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.76 | 21-23 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.69 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.52 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.43 | 10-14 |
| 008 Reforma - General Prim | 4 / 17 | 0.27 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.26 | 11-15 |
| 026 Reforma - Versalles | 10 / 14 | 0.00 | 0.20 | 6-13 |
| 020 Reforma- Río Támesis | 15 / 20 | 0.00 | 0.19 | 11-19 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.11 | 26-30 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (34/34) a 003 (1/29)
2. Llevar **6 bicis** de 116 (22/23) a 008 (4/17)
3. Llevar **6 bicis** de 085 (12/14) a 118 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2843 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
