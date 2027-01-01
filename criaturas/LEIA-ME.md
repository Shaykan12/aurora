# Criaturas da Aurora

Criaturas originais para o jogo **Aurora: Fios de Luz**.

| Arquivo | Luz | Ideia |
|---|---|---|
| `cajuba.glb` | Alvorada | Caju com perninhas, castanha de topete e orelhas de folha |
| `jangui.glb` | Maré | Filhote de peixe-boi com vela de jangada |
| `carnau.glb` | Brisa | Passarinho com leque de palha de carnaúba e testa vermelha, como o soldadinho-do-araripe |

- **`.glb`**: no Blender, Arquivo > Importar > glTF 2.0. Cada um tem duas peças, `_corpo` (cores nos vértices) e `_rosto` (desenho com transparência). Ainda não têm ossos nem animação.
- **`amigos.js`**: o código que gera os modelos (three.js). Mude as formas, cores e olhos em `AMIGOS` e chame `criarAmigo('cajuba')`. O segundo número controla o detalhe: menor é mais liso e mais pesado.
- No jogo eles usam sombra de desenho e contorno, que não vão no `.glb`.
- Medidas em metros, de frente para +Z, com os pés perto de y = 0.
