# Cómo sumar un proyecto al perfil

Cada proyecto es un bloque dentro de la sección **Proyectos** del `README.md` principal. Para sumar uno nuevo, por ejemplo un
marketplace de NFTs:

1. **Imagen:** guardala en esta carpeta como `assets/proyectos/<nombre>.png`. Medida: 2560 × 1240 px, o sea 1280 × 620 a 2x, como
   `tepostulo.png`. Un buen formato es la promesa del producto a la izquierda y una captura real a la derecha.
2. **Bloque:** copiá este bloque en el `README.md`, justo antes de `<!-- FIN DE PROYECTOS -->`. El más nuevo va abajo y TePostulo
   queda primero.

```markdown
<!-- PROYECTO: Nombre -->
### [Nombre](https://url-del-proyecto) &nbsp;<sub>`Web3 · Marketplace EVM`</sub>

[![Nombre: frase corta](assets/proyectos/nombre.png)](https://url-del-proyecto)

**Qué es, en una frase que venda.** Para quién es y qué problema le resuelve, en dos o tres líneas.

Qué construí yo: por ejemplo, backend y frontend del marketplace.

| | |
| --- | --- |
| **Red** | Ethereum, Polygon, Base… |
| **Destacado** | una cifra o un logro con su contexto |
| **En vivo** | [url](https://url-del-proyecto) |
| **Código** | [usuario/repo](https://github.com/usuario/repo) (si es público) |
| **Stack** | … |
<!-- FIN PROYECTO: Nombre -->
```

3. **Badges:** si el proyecto suma una tecnología nueva, agregá su badge en la fila de arriba del `README.md`.

**Categorías sugeridas:**
- `Producto · Web`
- `Web3 · NFTs`
- `Web3 · Marketplace EVM`
- `Web3 · Backend`

**Reglas:**
- Solo proyectos públicos o que se puedan mostrar.
- Ninguna clave, dirección privada ni dato de clientes.
- Las cifras van con su contexto, igual que en TePostulo.
