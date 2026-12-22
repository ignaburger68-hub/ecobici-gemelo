# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 18:33 (hora de Ciudad de México).

## Último pronóstico: 21/12 18:32 a 19:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 1.00 | 26-28 |
| 113 General Prim-Versalles | 0 / 12 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 27 / 28 | 0.00 | 0.99 | 25-28 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.93 | 7-10 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.88 | 13-18 |
| 115 Roma-Dinamarca | 5 / 23 | 0.66 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (29/29) a 113 (0/12)
2. Llevar **15 bicis** de 555 (27/28) a 115 (5/23)
3. Llevar **14 bicis** de 260 (18/18) a 114 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2478 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
