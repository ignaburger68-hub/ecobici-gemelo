# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 10:29 (hora de Ciudad de México).

## Último pronóstico: 30/11 10:29 a 11:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.98 | 24-28 |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.95 | 14-17 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.95 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (16/17) a 086 (0/15)
2. Llevar **15 bicis** de 117 (28/28) a 041 (0/30)
3. Llevar **9 bicis** de 113 (15/15) a 098 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

956 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
