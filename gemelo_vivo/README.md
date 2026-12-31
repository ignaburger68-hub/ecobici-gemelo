# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 20:11 (hora de Ciudad de México).

## Último pronóstico: 30/12 20:11 a 21:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 15-20 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.98 | 29-33 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.93 | 16-23 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.89 | 13-16 |
| 255 José Rosas Moreno-Guillermo  | 34 / 35 | 0.00 | 0.83 | 32-35 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.79 | 27-34 |
| 010 Reforma - Ramírez | 3 / 26 | 0.74 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 26 / 28 | 0.00 | 0.68 | 21-28 |
| 020 Reforma- Río Támesis | 18 / 20 | 0.00 | 0.65 | 15-20 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (20/20) a 010 (3/26)
2. Llevar **11 bicis** de 086 (13/16) a 041 (3/26)
3. Llevar **11 bicis** de 029 (33/33) a 112 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3125 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
