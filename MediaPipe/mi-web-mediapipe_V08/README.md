HTML web example based on Google MediaPipe

Version: 08

Featues:
    - Implementing MediaPipe on Your Own Website
    - Applying the H&T style to the website
    - Hands + Face + Posture + Object detection implemented
    - Gestures Counter
    - Combined Gestures detection
    - Sequence of detections implemented
    - Text-to-Speech implemented
    - Inhalation





Lexi - V08

Sí, es viable como prueba de concepto, con un límite importante: el sonido solo sirve para comparar una aspiración con otra en el mismo dispositivo, no para confirmar la dosis.

Ya tienes la función EXTRA en index.html, justo después de Combined. Está en la tarjeta de archivo de arriba (77 KB).

Cómo funciona

Background (opcional): pulsa para medir el ruido ambiente y vuelve a pulsar para parar. Sirve para ajustar el umbral de detección.
Reference: pulsa, realiza la aspiración patrón y vuelve a pulsar.
Start test: lo mismo con la aspiración a comparar. Solo se activa cuando hay referencia.
Resultado: la gráfica superpone ambas curvas en dB (azul la referencia, ámbar la medición) y una tabla compara siete criterios:

Criterio	                            Tolerancia inicial
Duración	                            ±25 %
Nivel de pico	                        ±3 dB
Tiempo hasta el pico	                ±0,5 s
Nivel medio	                            ±3 dB
Nivel mantenido (tramo central)	        ±3 dB
Caída tras el pico (hasta −6 dB)	    ±0,5 s
Forma de la curva (correlación)	        ≥ 0,80

Las tolerancias están en una constante (EX_TOL), así que son fáciles de cambiar cuando veáis resultados reales.

Avisos regulatorios

Hay un botón Notices fijo abajo a la derecha, visible en toda la aplicación. Abre un diálogo con privacidad, uso experimental y el aviso regulatorio, con el enlace al AI Helpdesk.
El mismo aviso regulatorio aparece también en el bloque de notas de la página.
Limitaciones que conviene tener claras

El navegador entrega niveles relativos (dBFS), no calibrados. Por eso solo se pueden comparar mediciones del mismo dispositivo, micrófono y distancia.
Desactivo la cancelación de eco, la supresión de ruido y el control automático de ganancia para no distorsionar el nivel. Algunos navegadores o micrófonos pueden ignorar estos ajustes.
Medir el sonido no confirma la dosis administrada. Una aspiración puede sonar bien y aun así no liberar la dosis esperada, o al revés. Este método solo podría detectar desviaciones gruesas, como una aspiración muy corta o débil.
Los pulsos cortos o los ruidos del entorno pueden alterar el resultado.
Según el uso previsto, la función podría entrar en la normativa de productos sanitarios o en la categoría de alto riesgo del EU AI Act. Antes de cualquier uso con pacientes, consulta al KI-Botschafter.
No he podido probar la captura de audio con un micrófono real. Lo he comprobado solo en sintaxis. Lo primero que os recomiendo es grabar varias aspiraciones de la misma persona para ver la dispersión real de los resultados antes de ajustar las tolerancias.