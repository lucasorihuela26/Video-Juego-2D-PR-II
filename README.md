# Full Throttle 2.0

**Trabajo de examen final — Programación II | UCES**  
**Autor:** Lucas Orihuela

Videojuego arcade de carreras 2D desarrollado en C++17 con SFML 3 y Code::Blocks. El objetivo es conducir, esquivar tráfico y superar desafíos en cinco modalidades.

## Modalidades

| Modo | Objetivo |
|---|---|
| Infinito | Sobrevivir y conseguir la mayor puntuación. |
| Persecución policial | Escapar de la policía durante 5 km. |
| Rival | Ganar una carrera de 5 km contra la IA. |
| Combustible | Recorrer la mayor distancia administrando combustible y recogiendo bidones. |
| Multijugador local | Competir entre dos jugadores en una carrera de 5 km con pantalla dividida. La salida es inmediata. |

## Características

Cuatro vehículos seleccionables, tráfico dinámico, curvas, lluvia, estrechamientos, monedas, escudos, Nitro, bonificaciones por casi roces, minimapa, música, efectos sonoros y récords locales.

## Controles

| Acción | Individual | Multijugador J1 | Multijugador J2 |
|---|---|---|---|
| Acelerar | W / arriba | W | Arriba |
| Frenar | S / abajo | S | Abajo |
| Girar | A/D o flechas | A/D | Izquierda/derecha |
| Nitro | Espacio | Shift izquierdo | Shift derecho |

Enter: confirmar. P: pausa. R: reiniciar (al finalizar en individual; revancha en multijugador). M: menú. Esc: volver en pantallas auxiliares. G: selección de autos en multijugador. F6: activar/desactivar música; F7/F8: ajustar volumen.

## Ejecutar sin Code::Blocks

Descomprimir la distribución portable en una carpeta con permisos de escritura y abrir `Full Throttle 2.0.exe`. Mantener `assets` y las siete DLL junto al ejecutable. Destinado a Windows de 64 bits compatible con SFML y OpenGL. No requiere instalar Code::Blocks ni SFML por separado.
