# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 18:44 (hora de Ciudad de México).

## Último pronóstico: 10/12 18:44 a 19:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 1.00 | 28-31 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 1.00 | 33-34 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.99 | 26-28 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 0.98 | 8-15 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.92 | 6-9 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.77 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 2 / 12 | 0.77 | 0.01 | 0-5 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.76 | 16-26 |
| 020 Reforma- Río Támesis | 2 / 17 | 0.72 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/31) a 117 (4/28)
2. Llevar **20 bicis** de 029 (32/34) a 107-108 (10/52)
3. Llevar **14 bicis** de 260 (20/20) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1707 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
