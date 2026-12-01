# Molde: mulher, 25 anos

Pessoa fictícia gerada por IA para mostrar o processo completo. Na vida real, as fotos de entrada são fotos de verdade tiradas com o celular.

## 1. Fotos de entrada

| Frente, neutro | Frente, sorrindo | Três quartos |
|---|---|---|
| ![](entrada/01-frente-neutro.jpg) | ![](entrada/02-frente-sorrindo.jpg) | ![](entrada/03-tres-quartos.jpg) |

| Perfil | Corpo inteiro, frente | Corpo inteiro, costas |
|---|---|---|
| ![](entrada/04-perfil.jpg) | ![](entrada/05-corpo-frente.jpg) | ![](entrada/06-corpo-costas.jpg) |

## 2. Cartão de identidade

[identidade.json](identidade.json)

## 3. Ficha técnica

![Ficha técnica](ficha.jpg)

Referências: as 6 fotos de entrada. Proporção 3:4, 2K, 2 variações (esta foi a escolhida).

```text
Photorealistic character reference sheet of the exact same real woman shown in reference photos 1 to 6, preserving her identity 100%: 25-year-old Brazilian woman, light warm skin with natural texture and light freckles across the nose and cheeks, long wavy brown hair past the shoulders, brown eyes, the same face shape, nose, lips, eyebrows and chin as in the photos, no makeup added. Outfit copied from the photos: plain white crew-neck t-shirt, light-blue straight jeans, white low-top sneakers. Layout: clean 6-panel grid, 3 columns x 2 rows, thin white gutters, seamless light gray studio background, soft even studio light, sharp focus, real camera photo look, no text, no labels. Top row: (1) chest-up portrait facing camera, natural open smile showing teeth; (2) full body head to toe, front view, standing straight, arms relaxed, face fully visible; (3) full body head to toe, back view showing her long wavy hair. Bottom row: three chest-up portraits facing camera: (4) neutral serious expression, mouth closed; (5) gentle closed-mouth smile; (6) wide natural smile showing teeth. Same face, freckles, hair and outfit in all panels. Do not beautify, do not change her features.
```

Observação da checagem: na ficha, as sardas ficaram mais fracas do que nas fotos de entrada. Na foto final, a frase "light freckles across the nose and cheeks" trouxe as sardas de volta. Se acontecer com você, use a correção da tabela em `05-checagem-de-fidelidade.md`.

## 4. JSON da foto de referência

[exemplo-cena-parque.json](../../skills/clone-ficha-tecnica/assets/exemplo-cena-parque.json): retrato ao ar livre no pôr do sol.

## 5. Foto final (perfil de WhatsApp/Instagram)

![Foto final](foto-final-perfil.jpg)

Referências: 1 = ficha, 2 = foto sorrindo de frente, 3 = foto de perfil. Proporção 1:1, 2K, 2 variações.

```text
Photorealistic photo of the exact same woman from image 1 (her character sheet) and images 2 and 3 (her own photos: smiling front view and side profile). Identity must match 100%: 25-year-old Brazilian woman, light warm skin with real texture and light freckles across the nose and cheeks, long wavy brown hair past the shoulders, brown eyes, her nose, lips and chin exactly as in her photos, no makeup added, plain white t-shirt. Scene: head-and-shoulders portrait outdoors in a city park at golden hour, she faces the camera with a gentle warm closed-mouth smile, relaxed shoulders, warm sunlight behind her through the trees making a soft rim light on her hair, soft green and golden bokeh background. Eye-level, 85mm lens, shallow depth of field, square frame with her face centered so it survives a circular profile-picture crop. Inviting, approachable mood. Real camera photo, natural skin, no beauty filter, do not change her features. No text, no logos, no watermark.
```

## Como as fotos de entrada deste molde foram simuladas

Primeiro foi gerado o rosto de frente (foto 1). As outras 5 fotos usaram a foto 1 como referência ("Same exact woman as image 1, identity kept 100% ..."), cada uma com o ângulo da tabela. Esse passo só existe porque o molde é fictício. Quem for se clonar usa as próprias fotos.
