# Molde: homem, 40 anos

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
Photorealistic character reference sheet of the exact same real man shown in reference photos 1 to 6, preserving his identity 100%: tall Brazilian man around 40, light-brown skin with natural texture, short dark brown hair with gray at the temples, short salt-and-pepper beard, brown eyes, the same face shape, nose, ears, eyebrows and forehead lines as in the photos. Outfit copied from the photos: plain navy blue crew-neck t-shirt, gray chino trousers, white low-top sneakers. Layout: clean 6-panel grid, 3 columns x 2 rows, thin white gutters, seamless light gray studio background, soft even studio light, sharp focus, real camera photo look, no text, no labels. Top row: (1) chest-up portrait facing camera, natural open smile showing teeth; (2) full body head to toe, front view, standing straight, arms relaxed, face fully visible; (3) full body head to toe, back view. Bottom row: three chest-up portraits facing camera: (4) neutral serious expression, mouth closed; (5) gentle closed-mouth smile; (6) wide natural smile showing teeth. Same face, hair, beard and outfit in all panels. Do not beautify, do not make him younger, do not change his features.
```

## 4. JSON da foto de referência

[exemplo-cena-escritorio.json](../../skills/clone-ficha-tecnica/assets/exemplo-cena-escritorio.json): desenvolvedor de perfil na mesa, luz de janela.

## 5. Foto final (perfil de WhatsApp/Instagram)

![Foto final](foto-final-perfil.jpg)

Referências: 1 = ficha, 2 = foto sorrindo de frente, 3 = foto de perfil. Proporção 1:1, 2K, 2 variações.

```text
Photorealistic photo of the exact same man from image 1 (his character sheet) and images 2 and 3 (his own photos: smiling front view and side profile). Identity must match 100%: tall Brazilian man around 40, light-brown skin with real texture, short dark brown hair with gray at the temples, short salt-and-pepper beard, brown eyes, his nose, ear and jawline exactly as in his side-profile photo (image 3), plain navy blue t-shirt. Scene: he sits at a light natural wood desk in a bright minimal home office, seen in side profile from his left, facing right, upper body leaning slightly forward, both hands on a black keyboard, looking at two monitors showing a dark code editor and a light dashboard, with a warm natural smile showing his teeth. Off-white wall, light wooden bookshelf with a few books at the upper right. Soft natural window daylight from the front-left, neutral color. Eye-level three-quarter side view, 35mm, shallow depth of field, square frame with his face inside the central area so it survives a circular profile-picture crop. Real camera photo, natural skin, no beauty filter, do not change his features. No text, no logos, no watermark.
```

## Como as fotos de entrada deste molde foram simuladas

Para criar uma pessoa fictícia consistente, primeiro foi gerado o rosto de frente (foto 1). As outras 5 fotos usaram a foto 1 como referência, com prompts como:

```text
Same exact man as image 1, identity kept 100% (...). Casual smartphone photo taken by a friend, chest-up, strict side profile: his whole head and body turned 90 degrees facing right, we see the full silhouette of forehead, nose, lips, chin, jaw, ear and neck. Neutral expression, mouth closed. Plain off-white wall at home, soft daylight. Real phone camera look, natural skin texture, no beauty filter, no text.
```

Esse passo só existe porque o molde é fictício. Quem for se clonar usa as próprias fotos.
