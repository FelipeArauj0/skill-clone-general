# Etapa 4: JSON da foto de referência

Quando a pessoa diz "quero uma foto igual a esta", transforme a foto de referência em JSON. O JSON guarda a receita da cena (pose, cenário, câmera, luz, cores e clima) sem guardar a identidade de quem aparece nela.

## Por que JSON

- O gerador recebe a cena descrita em campos, sem a imagem original. Assim o rosto de quem está na referência não contamina o clone.
- Marcas d'água e logos da referência não vão para a foto nova.
- A pessoa consegue editar um campo (por exemplo, trocar a pose ou a luz) sem reescrever tudo.

## Modelo

Use `assets/cena-template.json`. Campos principais:

| Campo | O que descrever |
|---|---|
| `image_type` | Tipo de foto (retrato editorial, lifestyle, produto, selfie...) |
| `subject.pose` | Posição do corpo, mãos, inclinação |
| `subject.head` | Para onde a cabeça e o olhar apontam |
| `subject.expression` | Expressão (fica vazio se a pessoa vai escolher) |
| `subject.wardrobe` | Roupa da referência (ou "use the outfit from the character sheet") |
| `environment` | Lugar, móveis, objetos, telas, fundo |
| `camera` | Altura, ângulo, enquadramento, lente, profundidade de campo, proporção |
| `lighting` | Tipo, direção, temperatura de cor, contraste |
| `color_palette` | 4 a 6 cores dominantes |
| `mood` | Clima em poucas palavras |
| `style` | Acabamento (foto natural, editorial, cinematográfico) |
| `watermark` | Sempre `"none"` |
| `adaptations` | Mudanças pedidas pela pessoa em relação à referência |

## Regras

1. **Não descreva a identidade** da pessoa da referência: nada de rosto, idade, etnia ou cabelo dela. O campo `subject` fala só de pose, roupa e gesto.
2. **Não remova marca d'água** da imagem original e não a use como referência visual quando ela tiver marca d'água ou for de banco de imagens. Use apenas o JSON.
3. **Mostre o JSON** para a pessoa e pergunte o que mudar. As perguntas mais úteis:
   - Manter a pose da referência ou virar o rosto para a câmera?
   - Qual expressão (veja a tabela de expressões em `04-foto-com-a-ficha.md`)?
   - Usar o cenário da referência ou o cenário dela (se ela tiver uma foto do próprio ambiente)?
   - Qual formato final (1:1 perfil, 4:5 post, 9:16 story)?
4. Registre as mudanças em `adaptations`.

## Cenário próprio da pessoa

Se a pessoa tiver uma foto do próprio escritório, estúdio ou quarto, ela entra como referência de ambiente na etapa 5, com a instrução explícita:

```text
use image {N} only for the room (walls, lights, desk, monitors), not for the pose or the person
```

## Exemplos

`assets/exemplo-cena-escritorio.json` (desenvolvedor de perfil na mesa, luz de janela) e `assets/exemplo-cena-parque.json` (retrato ao ar livre, pôr do sol).
