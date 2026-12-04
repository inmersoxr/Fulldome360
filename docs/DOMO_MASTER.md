# Domo Master — especificación de producto

## Objetivo
Crear un gemelo digital maestro, paramétrico y editable en Blender del Cinema Inmersivo de Doctor Brown Labs. Debe ser fiel a la infraestructura física y reutilizable para renders, animación de ensamblaje, referencias para generación audiovisual y futura integración web en PlayCanvas.

## Requisitos físicos
- Domo geodésico de frecuencia 4V, configuración 5/8 de esfera (no hemisfera 4/8).
- Diámetro nominal: 10 m. Como supuesto provisional, interpretar como diámetro de base; conservar ajustable y documentar la relación entre diámetro de base, esfera generatriz y altura resultante.
- Frame tubular de aluminio, con uniones, modular y desmontable. Representar la geometría 4V real y su truncamiento, no un entramado decorativo aproximado.
- Suelo nivelado; acceso directo a nivel del suelo.
- Puerta rectangular tipo residencial integrada al frame, sin túnel, vestíbulo ni extensiones exteriores. Referencia visual: [Fulldome.pro](https://fulldome.pro/domes/dome-10/). Representar cortina blackout; dimensiones y detalles de puerta pendientes de confirmación física.
- Dos cubiertas físicamente independientes: outer cover exterior negra blackout por encima del frame; inner cover blanca, lisa y continua, por debajo del frame hacia el interior. El frame queda entre ambas. La pantalla de proyección es una superficie hemisférica interior cuyo borde inferior coincide con el anillo perimetral elevado. La zona por debajo del anillo queda fuera de la superficie activa de proyección. Ajustar la cubierta exterior y el cerramiento inferior a la abertura del acceso, sin extender la pantalla activa hasta el suelo.
- Cubierta exterior personalizable gráficamente para branding integral. Pantalla interior preparada para material de proyección fulldome y texturas audiovisuales.
- Sistema de presión negativa entre cubiertas para mantener tensada la pantalla interior; representar de forma conceptual el extractor/conexión, sin inventar parámetros de presión o capacidad definitivos.

## Equipamiento y aforo
- Tres proyectores Full HD; sistema multiproyector con resolución comercial objetivo 4K (resolución efectiva pendiente de calibración).
- Anillo perimetral interior horizontal, modular e independiente, situado a la altura del primer nivel estructural del frame contado desde la base. Cumple dos funciones: soporte del sistema multiproyector mediante montajes individuales y delimitación del horizonte de la pantalla fulldome. Por encima del anillo se encuentra la superficie activa de proyección hemisférica; por debajo, la zona no proyectada con cerramiento oscuro, acceso y equipamiento. Referencia funcional: [despiece original de Fulldome.pro](https://fulldome.pro/wp-content/uploads/2018/06/banner-dome-scheme.png) y [sistema de soporte perimetral](https://fulldome.pro/blog/3m-dome-review/).
- Los tres proyectores se sitúan sobre el anillo a la altura indicada, no sobre el suelo ni suspendidos en la parte superior. No incorporar trusses superiores. Altura exacta, diámetro del anillo, perfil, fijaciones, posición angular, orientación e inclinación de proyectores se mantienen editables y provisionales hasta contrastarlos con la estructura física y la calibración óptica. No asumir una configuración certificada.
- Audio envolvente 7.1: siete altavoces y un subwoofer independientes; distribución editable alrededor del público.
- Hasta 45 personas sentadas, con mobiliario independiente y removible. Hasta 64 de pie, en configuración sin asientos. Capacidades objetivo del producto; no constituyen certificación de aforo.
- Mantener circulación y acceso visibles en la configuración de asientos.

## Capacidades exigidas al activo
Componentes independientes, editables y organizados semánticamente: frame, uniones, cubierta exterior, pantalla interior, acceso, presión negativa, anillo perimetral de proyección, cerramiento inferior no proyectado, proyectores y soportes, audio, mobiliario y suelo. Debe facilitar cambios de visibilidad, materiales y transparencias; vistas explotadas, rayos X, ensamblaje/desensamblaje, branding exterior, inspección desde fuera y cámara interior. Preparar la pantalla para mapeo correcto de contenido fulldome, y la geometría para futura exportación GLB a PlayCanvas. No se exige implementar esas interacciones web en el alcance actual.

## Dirección visual
Producto industrial realista y premium, iluminación de estudio, materiales coherentes y fondo neutro. Referencia narrativa: Circus of Now / 360 Move, como presentación modular de producto, no como referencia de la geometría física. No inventar componentes futuristas.

## Entregables y aceptación
- Domo_Master.blend editable y reproducible; scripts y recursos necesarios si se emplean.
- Renders de exterior en tres cuartos, frame descubierto, separación de las tres capas, rayos X con equipamiento, interior con asientos e interior despejado.
- Documentación de parámetros, supuestos y activos, con instrucciones suficientes para abrir y reutilizar el modelo.
- Evidencia visual de que la geometría 4V 5/8, ubicación de cubiertas, acceso sin túnel, anillo perimetral y límite de proyección, altura de proyectores, audio y mobiliario cumplen la especificación.

Las dimensiones no especificadas se mantienen configurables y se registran como provisionales. El modelo es de visualización; no sustituye cálculos estructurales, ópticos, acústicos, de ventilación ni seguridad de ocupación.
