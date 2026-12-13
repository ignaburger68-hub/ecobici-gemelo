# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 21:22 (hora de Ciudad de México).

## Último pronóstico: 12/12 21:22 a 22:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.66 | 11-15 |
| 026 Reforma - Versalles | 1 / 13 | 0.63 | 0.00 | 0-6 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.61 | 20-23 |
| 115 Roma-Dinamarca | 2 / 26 | 0.37 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.18 | 0.00 | 2-12 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 26 | 0.00 | 0.16 | 21-26 |
| 255 José Rosas Moreno-Guillermo  | 3 / 34 | 0.10 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 085 (0/14)
2. Llevar **5 bicis** de 113 (15/15) a 026 (1/13)
3. Llevar **8 bicis** de 086 (13/15) a 115 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1849 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
