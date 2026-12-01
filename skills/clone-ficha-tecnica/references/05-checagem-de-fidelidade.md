# Etapa 6: checagem de fidelidade

Compare cada imagem gerada com as fotos reais, lado a lado. Uma imagem só passa se todos os itens obrigatórios estiverem certos.

## Checklist

| # | Item | Obrigatório | O que olhar |
|---|---|---|---|
| 1 | Formato do rosto | Sim | Largura, comprimento, mandíbula, queixo |
| 2 | Nariz | Sim | Largura, ponta e projeção (confira com a foto de perfil) |
| 3 | Olhos e sobrancelhas | Sim | Formato, distância entre os olhos, espessura das sobrancelhas |
| 4 | Boca e dentes | Sim | Lábios, sorriso, aparelho, dentes característicos |
| 5 | Barba e bigode | Sim (se houver) | Densidade, falhas, fios brancos |
| 6 | Cabelo | Sim | Cor, textura, corte, entradas, comprimento |
| 7 | Óculos | Sim (se usar) | Formato, cor, espessura e tamanho no rosto |
| 8 | Pele | Sim | Tom, textura, sem aparência de plástico |
| 9 | Marcas registradas | Sim | Sardas, pintas, cicatrizes, covinhas |
| 10 | Idade aparente | Sim | Nem mais jovem nem mais velho |
| 11 | Corpo | Se aparecer | Altura relativa, ombros, biotipo |
| 12 | Mãos | Se aparecer | 5 dedos, sem deformação |
| 13 | Textos e logos | Sim | Nada de letras ou logos inventados |
| 14 | Pedido da cena | Sim | Pose, expressão, cenário e formato como no JSON |

## Correções

| Falha | Frase para acrescentar ao prompt |
|---|---|
| Rosto genérico, "parecido mas não é" | `the exact same person from image 1; keep the natural asymmetries and exact proportions of the face` |
| Mais jovem ou embelezado | `do not beautify, keep real age, forehead lines, pores and skin marks` |
| Nariz errado de lado | adicionar a foto de perfil como referência e `nose projection exactly as in the side-profile photo` |
| Óculos diferentes | `same eyeglasses as in image 1: {formato, cor, espessura}, same size on the face` |
| Marca registrada sumiu | repetir a marca no começo do prompt, com a palavra `clearly visible` |
| Pose copiada do cenário | `use image 4 only for the room, not the pose or the person` |
| Texto ou logo inventado | `screens and clothes with no readable text and no logos` |
| Mãos deformadas | `hands relaxed and natural, five fingers each` ou mudar o enquadramento para esconder as mãos |

Se duas tentativas seguidas falharem no mesmo item, mude a abordagem: troque a foto real usada como referência 2 ou 3, gere a partir de um painel diferente da ficha, ou aproxime o enquadramento.
