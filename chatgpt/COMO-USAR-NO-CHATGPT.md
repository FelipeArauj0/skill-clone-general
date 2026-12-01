# Como usar no ChatGPT

A skill segue o padrão aberto Agent Skills (pasta com um `SKILL.md`). O ChatGPT e o Codex leem esse mesmo formato, então não existe uma versão separada: é a mesma pasta `skills/clone-ficha-tecnica`.

O que muda é onde ela entra, conforme o seu plano.

## Planos com Skills (Business, Enterprise, Edu, Healthcare)

Pela central de ajuda da OpenAI (dez/2026), as Skills pessoais estão disponíveis nesses planos.

1. Baixe o [clone-ficha-tecnica.zip](https://github.com/FelipeArauj0/skill-clone-general/raw/main/download/clone-ficha-tecnica.zip) (pasta `download/` deste repositório).
2. No ChatGPT, abra **Plugins** na barra lateral e vá na aba **Skills**.
3. Clique em **Create** e depois em **Upload from your computer**.
4. Envie o arquivo. O ChatGPT verifica a skill antes de liberar.
5. Num chat, digite `@clone-ficha-tecnica` ou só peça: "quero criar minha ficha técnica de personagem".

Se a sua conta não aceitar o zip, envie a pasta `clone-ficha-tecnica` descompactada.

## Codex (CLI ou extensão)

Copie a pasta `skills/clone-ficha-tecnica` para `~/.agents/skills/` (vale para todos os projetos) ou para `.agents/skills/` dentro de um repositório. Chame com `$clone-ficha-tecnica`.

## Planos sem Skills (por exemplo, Free e Plus)

Use um **Projeto** do ChatGPT:

1. Crie um projeto chamado "Meu clone com IA".
2. Em **Instruções**, cole o conteúdo de [`instrucoes-projeto.md`](instrucoes-projeto.md).
3. Em **Arquivos**, envie os arquivos da pasta `skills/clone-ficha-tecnica/references/` e `skills/clone-ficha-tecnica/assets/`.
4. Converse dentro do projeto. O ChatGPT gera as imagens direto no chat.

O mesmo texto funciona como instruções de um GPT personalizado, se você preferir criar um.

## Dica para o gerador de imagem do ChatGPT

Envie as imagens na ordem da pilha de referências (ficha, foto sorrindo, foto de perfil, cenário) e cite cada uma pelo número no pedido, como no prompt da etapa 5.
