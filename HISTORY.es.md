[English](HISTORY.md) | **Español** · [Índice](README.es.md)

# Vealtrix Home · Historial del proyecto

Este registro reconstruye las pruebas de diciembre de 2026 a partir de notas de trabajo y capturas. Las fechas indican cuándo se documentó cada avance. El código original de cada fecha no se ha recuperado.

## 2026-12-06 · Primer diseño

El proyecto empezó con dos frases para controlar la casa por voz, «Ya llegué» y «A dormir». La primera meta fue combinar iluminación y respuestas habladas.

## 2026-12-12 · Selección de dispositivos

Se eligieron dos bombillos y un enchufe para probar la integración antes de ampliar el sistema.

## 2026-12-13 · Home Assistant y primera escena

- Home Assistant OS quedó operativo en VirtualBox sobre Windows.
- Se probaron dos bombillos y un enchufe mediante Smart Life y Tuya. Se añadieron dos televisores Samsung.
- Se guardó y probó la escena «Ya llegué» con dos fuentes de luz. Después se ejecutó la automatización que activa la escena y prepara una respuesta de bienvenida.
- Comenzó la instalación de Whisper.

## 2026-12-14 · Control por voz

- Se integraron Whisper para reconocer voz y Piper para sintetizarla. Se probó Assist en dispositivos móviles.
- Se recuperó el acceso al panel tras una interrupción de red. Se revisaron los recursos de la máquina virtual por la demora al transcribir.
- Se obtuvo una respuesta hablada al decir «Ya llegué».
- Se configuró «A dormir» para apagar dos luces y responder con una despedida. Añadir «adormir» permitió reconocer una variante de la transcripción. Se confirmó la respuesta y quedó por verificar el estado final de ambas luces.

## 2026-12-15 · Conectividad

Se registró una pérdida de conexión en un televisor. El 18 ya se había recuperado. La causa quedó sin determinar.

## 2026-12-18 · Iluminación, voz y TV

| Prueba | Resultado |
| --- | --- |
| Transcripción local en iPad, español de Colombia | Respuesta inicial más rápida. Sin medición de tiempos. |
| Activar Assist con «Dante» | Funcionó la primera vez. Las repeticiones fueron intermitentes. |
| Modo relax | Prueba satisfactoria en Assist con la luz del dormitorio configurada en tono cálido al 20 %. |
| Control del televisor | Volumen ajustado desde Home Assistant con el equipo encendido. |
| Wake on LAN | Botón vinculado. El televisor no se encendió durante la prueba. |
| Modo película | Propuesto para la sala. Pendiente de implementar y probar. |

## 2026-12-26 · Documentación

Se publicó la presentación de Vealtrix en GitHub. Se reconstruyeron los hitos de automatización y se identificaron las pruebas pendientes.

## Próximas pruebas

- [ ] Medir por separado la activación por voz y la ejecución de cada rutina.
- [ ] Confirmar el estado de ambas luces después de «A dormir».
- [ ] Probar la iluminación de «Modo película» independientemente del encendido del televisor.
