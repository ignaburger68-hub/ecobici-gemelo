# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 11:41 (hora de Ciudad de México).

## Último pronóstico: 03/12 11:41 a 12:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 008 Reforma - General Prim | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 107-108 Tolsa-Balderas | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 010 Reforma - Ramírez | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.98 | 15-18 |
| 260 Av. Juárez-Balderas | 0 / 17 | 0.95 | 0.00 | 1-9 |
| 031 Hamburgo - Insurgentes | 27 / 28 | 0.00 | 0.93 | 23-28 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.88 | 16-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 116 (18/18) a 255 (1/31)
2. Llevar **7 bicis** de 107-108 (12/12) a 260 (0/17)
3. Llevar **11 bicis** de 031 (27/28) a 256 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1174 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.107 | 0.040 |
| Sin resincronizar | 0.231 | 0.087 |
| Persistencia | 0.235 | 0.069 |
| Persistencia 0/1 | 0.235 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
