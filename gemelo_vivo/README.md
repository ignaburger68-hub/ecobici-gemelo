# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 21:00 (hora de Ciudad de México).

## Último pronóstico: 01/12 21:00 a 22:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 14 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 26 / 26 | 0.00 | 0.98 | 23-26 |
| 008 Reforma - General Prim | 0 / 13 | 0.98 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 0 / 20 | 0.97 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 26 / 26 | 0.00 | 0.97 | 18-26 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (26/26) a 117 (0/26)
2. Llevar **11 bicis** de 450 (26/26) a 086 (0/15)
3. Llevar **11 bicis** de 259 (21/22) a 116 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1071 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
