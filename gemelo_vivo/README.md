# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 09:18 (hora de Ciudad de México).

## Último pronóstico: 30/11 09:18 a 10:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 12-15 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.99 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.99 | 27-30 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.93 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.92 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (29/30) a 555 (3/35)
2. Llevar **11 bicis** de 113 (15/15) a 270 (0/32)
3. Llevar **10 bicis** de 115 (18/21) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

951 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.058 |
| Persistencia 0/1 | 0.237 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
