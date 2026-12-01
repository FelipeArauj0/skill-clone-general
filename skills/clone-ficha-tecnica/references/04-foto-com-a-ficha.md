# Etapa 5: foto nova com a ficha

## Pilha de referências (sempre nesta ordem)

| Imagem | O que é | Quando usar | Instrução no prompt |
|---|---|---|---|
| 1 | Ficha técnica aprovada | Sempre | `his/her character sheet` |
| 2 | Foto real sorrindo de frente (entrada nº 2) | Sempre que houver sorriso ou dentes | `his/her real smiling photo` |
| 3 | Foto real de perfil (entrada nº 4) | Cena de lado ou três quartos | `his/her real side-profile photo` |
| 4 | Foto do cenário da pessoa | Opcional | `use image 4 only for the room, not the pose or the person` |

Nunca coloque na pilha a foto de referência de outra pessoa nem uma imagem com marca d'água. A cena vem só do JSON.

## Prompt (em inglês)

```text
Photorealistic photo of the exact same {man/woman} from image 1 (his/her character sheet) and images 2 and 3 (his/her real photos).
Identity must match 100%: {IDENTITY}. {Nose, ear and jawline exactly as in the side-profile photo (image 3).}
Pose: {subject.pose + subject.head from the JSON}.
Expression: {expression from the table below}.
Wardrobe: {from the JSON, or "the outfit from the character sheet"}.
Setting: {environment from the JSON}. {If image 4: use image 4 only for the room, not the pose or the person.}
Camera: {camera from the JSON}. {Framing rule for the format.}
Lighting: {lighting from the JSON}. Mood: {mood}.
Real camera photo, natural skin texture, no beauty filter, do not beautify or change his/her features. No text, no logos, no watermark.
```

Gere 2 variações e passe pela checagem de fidelidade.

## Expressões

| Pedido da pessoa | Texto no prompt |
|---|---|
| Sorrindo | `natural warm smile, lips parted showing teeth{, with his/her braces visible}` |
| Sério suave | `soft gentle seriousness, calm and focused, relaxed face, mouth closed with the hint of a slight friendly smile at the corners, warm and approachable, not stern` |
| Neutro | `neutral relaxed expression, mouth closed` |
| Sorriso de boca fechada | `gentle closed-mouth smile, warm eyes` |
| Risada | `genuine laugh, eyes crinkled, head slightly tilted back` |
| Confiante | `confident subtle smile, chin slightly up, direct eye contact` |
| Pensativo | `thoughtful look, eyes slightly off camera, relaxed mouth` |

## Formatos e enquadramento

| Uso | Proporção | Regra de enquadramento |
|---|---|---|
| Foto de perfil (WhatsApp, Instagram, LinkedIn) | 1:1 | `face inside the central area of the square frame so it survives a circular profile-picture crop` |
| Post de feed | 4:5 | `subject in the upper two thirds, leave room for text at the bottom` (se for ter texto) |
| Story, Reels, TikTok | 9:16 | `keep the face out of the top 15% and bottom 20% of the frame` |
| Capa de vídeo, banner | 16:9 | `subject on one third, empty space on the other side for a title` |

## Quando a pessoa quer mudar a pose da referência

Se a referência é de perfil e a pessoa quer olhar para a câmera, mantenha o resto do JSON e troque só `subject.head`:

```text
same pose as the reference, but head turned toward the camera, eyes looking into the lens
```
