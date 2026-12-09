# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 17:31 (hora de Ciudad de México).

## Último pronóstico: 09/12 17:31 a 18:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.7 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 8 | 0.97 | 0.09 | 0-7 |
| 115 Roma-Dinamarca | 2 / 14 | 0.96 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 0 / 27 | 0.95 | 0.00 | 1-9 |
| 031 Hamburgo - Insurgentes | 4 / 28 | 0.91 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.90 | 0.00 | 1-9 |
| 010 Reforma - Ramírez | 1 / 21 | 0.86 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 11 | 0.75 | 0.05 | 0-8 |
| 116 Londres-Roma | 15 / 18 | 0.00 | 0.74 | 8-17 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (11/18) a 115 (2/14)
2. Llevar **11 bicis** de 116 (15/18) a 031 (4/28)
3. Llevar **8 bicis** de 114 (22/23) a 008 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1630 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
