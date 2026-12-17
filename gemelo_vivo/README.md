# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 17:43 (hora de Ciudad de México).

## Último pronóstico: 17/12 17:43 a 18:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 15 km/h · día hábil

El clima multiplica los **retiros por 0.75** y las **devoluciones por 0.80** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.95 | 26-32 |
| 012 Río Lerma - Villalongín | 11 / 11 | 0.23 | 0.91 | 0-9 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.87 | 9-16 |
| 115 Roma-Dinamarca | 4 / 25 | 0.80 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 23 / 31 | 0.00 | 0.71 | 26-31 |
| 260 Av. Juárez-Balderas | 10 / 19 | 0.00 | 0.66 | 13-19 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.66 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 3 / 16 | 0.63 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 4 / 17 | 0.62 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (31/32) a 026 (0/15)
2. Llevar **15 bicis** de 555 (23/31) a 115 (4/25)
3. Llevar **9 bicis** de 086 (14/16) a 020 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2189 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
