# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 16:39 (hora de Ciudad de México).

## Último pronóstico: 11/12 16:38 a 17:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 086 Sullivan-Insurgentes | 9 / 12 | 0.00 | 0.98 | 8-12 |
| 008 Reforma - General Prim | 0 / 15 | 0.96 | 0.01 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.88 | 25-30 |
| 048 Independencia - Azueta | 6 / 7 | 0.11 | 0.88 | 3-7 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.84 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.76 | 13-19 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.64 | 0.00 | 0-9 |
| 026 Reforma - Versalles | 10 / 14 | 0.01 | 0.41 | 6-14 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (21/21) a 041 (1/29)
2. Llevar **8 bicis** de 086 (9/12) a 085 (1/15)
3. Llevar **8 bicis** de 113 (14/14) a 008 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1769 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.203 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
