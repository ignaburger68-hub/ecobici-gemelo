# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 10:44 (hora de Ciudad de México).

## Último pronóstico: 29/11 10:44 a 11:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 0 / 34 | 0.97 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.94 | 25-33 |
| 020 Reforma- Río Támesis | 1 / 23 | 0.92 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.88 | 0.00 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.86 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.77 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (33/33) a 041 (2/29)
2. Llevar **15 bicis** de 119 (26/27) a 029 (0/34)
3. Llevar **14 bicis** de 270 (29/32) a 020 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

886 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
