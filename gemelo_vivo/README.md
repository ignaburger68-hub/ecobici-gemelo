# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 17:07 (hora de Ciudad de México).

## Último pronóstico: 11/12 17:07 a 18:07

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
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.01 | 0.99 | 8-12 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.90 | 8-14 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.90 | 26-30 |
| 048 Independencia - Azueta | 7 / 8 | 0.03 | 0.87 | 3-8 |
| 008 Reforma - General Prim | 1 / 14 | 0.84 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.72 | 0.00 | 1-11 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.67 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 10 / 13 | 0.02 | 0.54 | 6-13 |
| 010 Reforma - Ramírez | 7 / 26 | 0.48 | 0.00 | 0-10 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (21/21) a 003 (1/30)
2. Llevar **10 bicis** de 086 (12/12) a 020 (3/21)
3. Llevar **8 bicis** de 098 (29/30) a 008 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1771 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
