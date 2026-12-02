# Actualizar enlaces a la documentación de React

El equipo de React publicó su nueva documentación en 2023 y conservó el contenido anterior en un archivo. Si mantienes un tutorial que todavía enlaza a ese archivo, ¿qué enlaces puedes actualizar con ayuda del nombre de la URL y cuáles requieren leer la página? [Anuncio de React](https://react.dev/blog/2023/03/16/introducing-react-dev).

El 2 de diciembre de 2026 probamos tres páginas en la versión pública de Mapa de redirecciones SEO. Es una prueba independiente de la herramienta con documentación pública. El CSV recoge destinos editoriales para actualizar enlaces de un tutorial. Las páginas del archivo siguen disponibles y cada una recomienda lecturas modernas sobre el mismo tema.

| Página de origen | Destino aprobado | Qué ocurrió en la prueba |
|---|---|---|
| [Conditional Rendering](https://legacy.reactjs.org/docs/conditional-rendering.html) | [Conditional Rendering](https://react.dev/learn/conditional-rendering) | La herramienta sugirió el destino. Comprobamos el enlace recomendado en la página antigua y aceptamos la pareja. |
| [Lists and Keys](https://legacy.reactjs.org/docs/lists-and-keys.html) | [Rendering Lists](https://react.dev/learn/rendering-lists) | El destino quedó vacío. La página antigua recomienda la guía moderna sobre cómo renderizar listas y elegir claves. Introdujimos la URL manualmente. |
| [Using the State Hook](https://legacy.reactjs.org/docs/hooks-state.html) | [useState](https://react.dev/reference/react/useState) | El destino quedó vacío. La página antigua recomienda dos lecturas. Elegimos la referencia de la API para un tutorial que explica cómo llamar a ese Hook. |

Con las seis direcciones cargadas, la herramienta presentó **una sugerencia y dos filas sin destino**. Tras revisar las páginas de origen y completar esas dos filas, quedaron **tres parejas aprobadas**. La muestra ilustra el límite de comparar palabras de la URL cuando cambia la terminología entre versiones.

## Reproducir la prueba

1. Abre la [herramienta publicada](https://lobitoisaias.github.io/mapa-de-redirecciones/).
2. Copia las tres líneas de [URLs antiguas](urls-antiguas.txt) en el primer campo y las de [URLs nuevas](urls-nuevas.txt) en el segundo.
3. Pulsa **Buscar destinos** y compara las propuestas iniciales con la tabla.
4. Abre las páginas antiguas, consulta sus recomendaciones y completa los dos destinos vacíos.
5. Aprueba las tres parejas y pulsa **Descargar CSV aprobado**. Compara las columnas con el [mapa revisado](mapa-aprobado.csv).
