# Etapa 3: ficha técnica de personagem

A ficha é uma única imagem com 6 painéis da mesma pessoa. Ela vira a referência oficial do clone: toda foto nova parte dela.

## Layout padrão (3 colunas x 2 linhas, formato 3:4)

| Linha | Painel 1 | Painel 2 | Painel 3 |
|---|---|---|---|
| Cima | Peito pra cima, de frente, sorriso aberto com dentes | Corpo inteiro, de frente, braços soltos, rosto visível | Corpo inteiro, de costas |
| Baixo | Peito pra cima, de frente, neutro, boca fechada | Peito pra cima, de frente, sorriso suave de boca fechada | Peito pra cima, de frente, sorriso largo com dentes |

Fundo cinza claro de estúdio, luz suave e uniforme, divisórias brancas finas, sem texto.

## Referências

1 a 6: as 6 fotos de entrada, na ordem da etapa 1.
7 (opcional): foto de detalhe de uma marca registrada. Diga no prompt que ela serve só para aquele detalhe.

## Prompt (em inglês)

Substitua o que está entre chaves. `{IDENTITY}` é o campo `identity_prompt_en` do cartão de identidade.

```text
Photorealistic character reference sheet of the exact same real {man/woman} shown in reference photos 1 to 6, preserving {his/her} identity 100%: {IDENTITY}.
{OPTIONAL: Reference photo 7 is used only to map {the detail}; it must look exactly like that in every panel where it is visible.}
Outfit copied from the photos: {OUTFIT}.
Layout: clean 6-panel grid, 3 columns x 2 rows, thin white gutters, seamless light gray studio background, soft even studio light, sharp focus, real camera photo look, no text, no labels.
Top row: (1) chest-up portrait facing camera, natural open smile showing teeth; (2) full body head to toe, front view, standing straight, arms relaxed, face fully visible; (3) full body head to toe, back view.
Bottom row: three chest-up portraits facing camera: (4) neutral serious expression, mouth closed; (5) gentle closed-mouth smile; (6) wide natural smile showing teeth.
Same face, hair, {signature marks} and outfit in all panels. Do not beautify, do not change {his/her} age or features.
```

Configuração sugerida: proporção 3:4, resolução 2K, 2 variações.

## Como escolher a melhor variação

Passe as duas pela checagem de fidelidade (`05-checagem-de-fidelidade.md`). Também confira:

- os 6 painéis têm o mesmo fundo e o mesmo tamanho;
- o painel 2 mostra a cabeça inteira (às vezes o modelo corta o rosto no corpo inteiro);
- as marcas registradas aparecem nos painéis de sorriso.

## Problemas comuns e correções

| Problema | Correção no prompt |
|---|---|
| Rosto mais jovem ou "bonito demais" | `do not make {him/her} younger, keep forehead lines, pores and skin marks` |
| Sardas ou pintas somem | `keep the light freckles across the nose and cheeks clearly visible in every close-up` |
| Óculos mudam de formato | `same {thick black rounded-square acetate} eyeglasses as in the photos, same size on the face` |
| Aparelho some no sorriso | adicione a foto de detalhe como referência 7 e repita `fixed silver metal braces on every visible tooth` |
| Cabeça cortada no corpo inteiro | `panel 2 must show the full head and face` |
| Painéis com fundos diferentes | `same seamless light gray background in all six panels` |
