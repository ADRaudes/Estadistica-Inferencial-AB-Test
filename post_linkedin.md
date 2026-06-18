# Borrador — Post de LinkedIn

> Texto listo para copiar y pegar. Sube junto al post la imagen `Excel/capturas/resumen.png` (o la copia en tu Escritorio, carpeta `LinkedIn_AB_Test/`) — los posts con imagen rinden mucho mejor.

---

¿Cómo sabes si un cambio en tu web de verdad funciona… o solo tuviste suerte?

Acabo de terminar un proyecto de estadística inferencial aplicada: un A/B test de conversión de punta a punta, hecho íntegramente en Excel.

El caso: una tienda online prueba dos versiones de su página de producto —la actual y una nueva— sobre 4.000 visitantes asignados al azar. La nueva convirtió más (12,9% vs 9,3%)… pero la pregunta de fondo no es esa, sino: ¿esa diferencia es real o es casualidad?

Para responderlo no basta con comparar porcentajes:

- Prueba de hipótesis (Chi-cuadrado): p-valor = 0,0003. Si las dos páginas fueran iguales, una diferencia así ocurriría 3 veces de cada 10.000. No es azar.
- Intervalo de confianza al 95%: la mejora real está entre +1,66 y +5,54 puntos porcentuales. Como no incluye el cero, confirma el resultado.
- Impacto de negocio: con 50.000 visitas/mes, se traduce en ~1.800 compras adicionales por mes (rango 850–2.750).

Bonus de exploración de datos: la media del monto de compra estaba inflada por 28 pedidos atípicos. Tras aislarlos con el método IQR, la media se acercó a la mediana. Con datos de cola larga, se reporta la mediana, no la media.

Recomendación: lanzar la página nueva. La mejora es real, medible y significativa.

Lo que me llevo: el valor de un analista no está en ver qué número es más grande, sino en demostrar si la diferencia significa algo y traducirla a una decisión de negocio.

(Dataset simulado para práctica de portafolio.)

Proyecto completo en mi GitHub: https://github.com/ADRaudes/Estadistica-Inferencial-AB-Test

#DataAnalytics #Estadística #ABTesting #Excel #AnálisisDeDatos #DataAnalyst #Portafolio

---

## Versión corta (alternativa)

Nuevo proyecto de portafolio: un A/B test de conversión con estadística inferencial, hecho en Excel.

Una tienda probó una página nueva vs la actual sobre 4.000 visitantes. La nueva convirtió 12,9% vs 9,3%. ¿Real o casualidad?

- Chi-cuadrado: p = 0,0003 → significativo.
- IC 95% del lift: entre +1,66 y +5,54 pp → no incluye el 0.
- Impacto: ~1.800 compras adicionales al mes.

Un buen análisis no compara números: demuestra si la diferencia es real y la convierte en una decisión.

(Dataset simulado para práctica.)

Repo: https://github.com/ADRaudes/Estadistica-Inferencial-AB-Test

#DataAnalytics #ABTesting #Estadística #Excel #DataAnalyst
