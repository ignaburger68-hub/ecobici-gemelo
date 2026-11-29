# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 09:33 (hora de Ciudad de México).

## Último pronóstico: 29/11 09:33 a 10:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.90 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 1 / 23 | 0.90 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.89 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.84 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 2 / 34 | 0.75 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.63 | 0.00 | 0-9 |
| 026 Reforma - Versalles | 3 / 15 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 048 (11/11) a 020 (1/23)
2. Llevar **11 bicis** de 555 (31/33) a 008 (0/17)
3. Llevar **12 bicis** de 270 (29/32) a 010 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

881 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
