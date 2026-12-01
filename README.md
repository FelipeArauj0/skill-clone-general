# Clone com IA: ficha técnica de personagem

Skill para **Claude** e **ChatGPT** que guia qualquer pessoa, passo a passo, a criar o próprio clone com IA: uma ficha técnica de personagem feita a partir das suas fotos, e fotos novas fiéis ao seu rosto, copiando a pose e o clima de qualquer foto de referência.

Criada por **Felipe Araujo**, CEO da [Okasio](https://okasio.com.br).

| Molde | Ficha técnica | Foto final |
|---|---|---|
| Homem, 40 anos | <img src="moldes/homem-40/ficha.jpg" width="260"> | <img src="moldes/homem-40/foto-final-perfil.jpg" width="260"> |
| Mulher, 25 anos | <img src="moldes/mulher-25/ficha.jpg" width="260"> | <img src="moldes/mulher-25/foto-final-perfil.jpg" width="260"> |

*As pessoas dos moldes são fictícias, geradas por IA.*

## Como funciona

1. **Fotos de entrada**: você tira 6 fotos em ângulos fixos (frente, sorrindo, três quartos, perfil, corpo inteiro de frente e de costas).
2. **Cartão de identidade**: a IA descreve os seus traços em JSON, e você confirma.
3. **Ficha técnica**: uma imagem de 6 painéis que vira a referência oficial do seu clone.
4. **JSON da foto de referência**: você manda uma foto que quer copiar e a IA transforma em uma "receita" de pose, cenário, câmera e luz.
5. **Foto nova**: o seu clone dentro da cena, fiel ao seu rosto.
6. **Checagem de fidelidade**: comparação item por item com as suas fotos reais, e correção do que fugiu.

O passo a passo completo está em [`skills/clone-ficha-tecnica/SKILL.md`](skills/clone-ficha-tecnica/SKILL.md).

## Instalar

Baixe o pacote pronto: **[clone-ficha-tecnica.zip](https://github.com/FelipeArauj0/skill-clone-general/raw/main/download/clone-ficha-tecnica.zip)** (fica na pasta `download/`).

### Claude (site e app)

1. Em **Configurações**, ative a execução de código e a criação de arquivos.
2. Vá em **Customize > Skills**, clique em **+**, depois em **Create skill** e **Upload a skill**.
3. Envie o `clone-ficha-tecnica.zip`.
4. Num chat, peça: "quero criar minha ficha técnica de personagem".

### Claude Code

Copie a pasta `skills/clone-ficha-tecnica` para `~/.claude/skills/`.

### ChatGPT e Codex

Veja [`chatgpt/COMO-USAR-NO-CHATGPT.md`](chatgpt/COMO-USAR-NO-CHATGPT.md). Nos planos com Skills, é o mesmo zip. Nos outros, use as instruções prontas para Projetos do ChatGPT.

## Exemplos de pedido

- "Quero criar meu clone com IA. Por onde começo?"
- "Aqui estão minhas 6 fotos. Monta minha ficha técnica."
- "Copia o JSON dessa foto e faz uma foto minha igual, de perfil, sorrindo."
- "Faz uma foto de perfil pro WhatsApp com a minha ficha, séria mas simpática."

A skill funciona com o gerador de imagem que você tiver (o do ChatGPT, Gemini, Magnific e outros). Se o assistente não tiver gerador conectado, ele entrega os prompts prontos para você colar.

## Moldes

Dois exemplos completos, com fotos de entrada, cartão de identidade, ficha, foto final e todos os prompts usados:

- [`moldes/homem-40`](moldes/homem-40)
- [`moldes/mulher-25`](moldes/mulher-25)

Use os moldes para conferir se as suas fotos estão no padrão.

## Estrutura

```text
skills/clone-ficha-tecnica/   a skill (é esta pasta que vai no zip)
download/                     o zip pronto para enviar ao Claude ou ao ChatGPT
  SKILL.md                    passo a passo principal
  references/                 guias de cada etapa
  assets/                     modelos JSON e exemplos de cena
chatgpt/                      instalação no ChatGPT e instruções para Projetos
moldes/                       exemplos completos (pessoas fictícias)
```

## Uso responsável

Use para clonar o seu próprio rosto, ou o de um adulto que autorizou por escrito. A skill recusa pedidos com menores de idade, pessoas famosas sem autorização, golpes, perfis falsos e conteúdo íntimo ou difamatório. Detalhes em [`06-uso-responsavel.md`](skills/clone-ficha-tecnica/references/06-uso-responsavel.md).

## Privacidade

Fotos do rosto são dado pessoal sensível (biometria). **Nunca suba as suas fotos de entrada, o seu cartão de identidade ou a sua ficha em um repositório público**, nem dentro de um fork deste. O `.gitignore` deste repositório já ignora as pastas `minhas-fotos/`, `fotos/`, `privado/` e `meu-clone/` para ajudar.

## Licença e créditos

© 2026 Okasio / Felipe Araujo, CEO da Okasio.

Licença [CC BY 4.0](LICENSE): livre para usar, adaptar e compartilhar, inclusive em uso comercial, mantendo o crédito a Felipe Araujo / Okasio. As fotos que você criar com a skill são suas e não precisam de crédito. Como dar crédito e uso da marca em [NOTICE.md](NOTICE.md).
  
E aí, vamos trabalhar juntos? Qual é a ocasião da sua empresa?
Contatos: Instagram [@okasiotec](https://instagram.com/okasiotec) · [okasio.com.br](https://okasio.com.br)    
