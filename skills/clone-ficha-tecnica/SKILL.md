---
name: clone-ficha-tecnica
description: Cria a ficha técnica de personagem (clone com IA) de uma pessoa a partir das fotos dela e gera novas fotos fiéis ao rosto, copiando o JSON de uma foto de referência.
license: CC BY-NC 4.0. © 2026 Okasio / Felipe Araujo. Veja LICENSE e NOTICE.md no repositório.
metadata:
  author: Okasio / Felipe Araujo
  version: "1.0.0"
  repository: https://github.com/FelipeArauj0/skill-clone-general
---

# Clone com IA: ficha técnica de personagem

Esta skill guia a pessoa, passo a passo, para criar o "clone" dela com IA:

1. **Fotos de entrada**: 6 fotos reais da pessoa, em ângulos fixos.
2. **Cartão de identidade**: uma descrição detalhada do rosto, em JSON.
3. **Ficha técnica de personagem**: uma imagem de 6 painéis que vira a referência oficial do clone.
4. **JSON da foto de referência**: a "receita" de uma foto que a pessoa quer copiar (pose, cenário, luz, câmera).
5. **Foto nova com a ficha**: o clone dentro da cena do JSON, fiel ao rosto.
6. **Checagem de fidelidade**: comparar com as fotos reais e corrigir.

Converse com a pessoa no idioma dela. Os prompts que vão para o gerador de imagem ficam em inglês, porque os modelos de imagem seguem melhor instruções em inglês.

## Regra zero: só o próprio rosto (ou com autorização)

Antes de qualquer coisa, confirme que as fotos são da própria pessoa ou de alguém que autorizou por escrito. Recuse com gentileza, em uma frase, quando:

- a pessoa for menor de 18 anos;
- for uma pessoa famosa ou pública sem autorização dela;
- o objetivo for enganar alguém: se passar por outra pessoa, golpe, perfil falso, conteúdo íntimo ou difamatório.

Não remova marca d'água de fotos de banco de imagem nem de fotos de terceiros. Quando a referência tiver marca d'água, extraia só o JSON dela (etapa 4) e gere uma foto nova do zero. Detalhes em `references/06-uso-responsavel.md`.

## Etapa 0: entender o pedido

Pergunte só o que faltar, em uma mensagem curta:

- O que ela quer agora: (a) criar a ficha, (b) uma foto nova a partir de uma ficha que já existe, ou (c) as duas coisas.
- Qual gerador de imagem ela usa (o seu próprio, se você tiver uma ferramenta de imagem conectada, ou ChatGPT, Gemini/Nano Banana, Magnific, Midjourney...). Se você não tiver ferramenta de imagem, entregue os prompts prontos para ela colar.
- Para a foto nova: formato (perfil de WhatsApp/Instagram, post, story, capa) e expressão.

## Etapa 1: fotos de entrada

Peça as 6 fotos do padrão (detalhes, dicas e erros comuns em `references/01-fotos-de-entrada.md`):

| # | Ângulo | Expressão |
|---|---|---|
| 1 | Frente, do peito pra cima | Neutra, boca fechada |
| 2 | Frente, do peito pra cima | Sorriso aberto, mostrando os dentes |
| 3 | Três quartos (cabeça virada uns 45°) | Neutra |
| 4 | Perfil (de lado, 90°) | Neutra |
| 5 | Corpo inteiro, de frente | Neutra, braços soltos |
| 6 | Corpo inteiro, de costas | — |

Pergunte quais são as **marcas registradas** do rosto, aquilo que, se sumir, a pessoa não se reconhece: aparelho nos dentes, sardas, pintas, cicatriz, covinha, entradas no cabelo, fios brancos, formato e cor dos óculos. Essas marcas entram em todos os prompts.

## Etapa 2: cartão de identidade

Olhe as fotos e preencha `assets/identidade-template.json`: formato do rosto, pele, cabelo, sobrancelhas, olhos, nariz (use a foto de perfil para a projeção), boca e dentes, barba, óculos, marcas registradas, altura e biotipo, e a roupa da ficha. Descreva só o que está nas fotos, sem embelezar. Mostre o cartão para a pessoa confirmar ou corrigir antes de gerar.

O campo `identity_prompt_en` do cartão é o bloco de identidade em inglês que você vai reutilizar em todos os prompts.

## Etapa 3: ficha técnica de personagem

Use o layout padrão de 6 painéis e o prompt de `references/02-ficha-tecnica.md`:

- Referências: as 6 fotos de entrada (mais uma foto de detalhe, se houver uma marca registrada difícil, como aparelho nos dentes).
- Formato 3:4, fundo cinza claro de estúdio, roupa lisa.
- Gere 2 variações e escolha a mais fiel com a checagem da etapa 6.

A ficha aprovada vira a **referência oficial** do clone. Oriente a pessoa a guardá-la em um lugar privado.

## Etapa 4: JSON da foto de referência

Quando a pessoa mandar uma foto que quer copiar, transforme a foto em JSON com o modelo `assets/cena-template.json` (guia em `references/03-json-da-foto.md`):

- Descreva pose, cenário, câmera, luz, cores e clima.
- **Não copie a identidade** de quem aparece na referência. O rosto vem sempre da ficha.
- Mostre o JSON para a pessoa e pergunte o que ela quer mudar (pose de frente ou de lado, expressão, roupa, cenário dela).

Se ela tiver uma foto do próprio cenário (escritório, estúdio), use essa foto como referência só do ambiente: "use image N only for the room, not the pose or the person".

## Etapa 5: foto nova com a ficha

Monte a pilha de referências sempre nesta ordem e diga no prompt o papel de cada imagem (guia em `references/04-foto-com-a-ficha.md`):

1. **Imagem 1**: ficha técnica (identidade, roupa e proporções).
2. **Imagem 2**: foto real sorrindo de frente (dentes, sorriso, marcas).
3. **Imagem 3**: foto real de perfil, quando a cena for de lado ou três quartos (nariz, queixo, orelha).
4. **Imagem 4** (opcional): foto do cenário da pessoa, só para o ambiente.

Junte no prompt: o bloco de identidade + a cena do JSON + a expressão + o enquadramento do formato + as restrições ("do not beautify", "no text, no logos, no watermark"). Gere 2 variações.

Para foto de perfil (WhatsApp/Instagram), use 1:1 com o rosto dentro da área central, porque as redes cortam a foto em círculo.

## Etapa 6: checagem de fidelidade

Compare cada resultado com as fotos reais, item por item, usando `references/05-checagem-de-fidelidade.md`: formato do rosto, nariz, olhos, sobrancelhas, boca e dentes, barba, cabelo, óculos, pele, marcas registradas, proporção do corpo, mãos e textos espúrios. Se algo falhar, corrija com a frase específica da tabela e gere de novo. Não entregue um resultado que você mesmo não reconheceria como a pessoa.

## Padrões que aumentam a fidelidade

- Nunca peça "a person like this". Peça "the exact same person from image 1" e descreva os traços.
- Diga o papel de cada imagem de referência. Uma imagem de cenário sem essa instrução contamina a pose e o rosto.
- Repita as marcas registradas em todos os prompts, inclusive na ficha.
- Use a foto de perfil real sempre que a cena mostrar o rosto de lado.
- Proíba o embelezamento: "do not beautify, do not change his/her features, natural skin texture, no beauty filter".
- Gere 2 variações por pedido e escolha. É mais barato do que refazer.
- Para expressões, use as definições de `references/04-foto-com-a-ficha.md` ("sério suave" não é "bravo").
- Telas, camisetas e paredes tendem a ganhar letras e logos inventados: peça "no readable text, no logos".

## Moldes de exemplo

O repositório traz dois moldes completos (pessoas fictícias geradas por IA), com fotos de entrada, ficha, foto final e todos os prompts usados: `moldes/homem-40` e `moldes/mulher-25` em https://github.com/FelipeArauj0/skill-clone-general. Use-os para mostrar à pessoa como devem ficar as fotos dela.

## Privacidade

Fotos do rosto são dado pessoal sensível (biometria) em várias leis, inclusive a LGPD no Brasil. Recomende que a pessoa guarde fotos, cartão e ficha em pastas privadas e nunca suba nada disso em repositório público.

---

Skill criada por Felipe Araujo, CEO da Okasio. Licença CC BY-NC 4.0: pode usar e adaptar com crédito, sem vender a skill.
