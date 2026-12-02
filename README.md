# Bairro dos Agentes

Veja os agentes do **Claude Code** trabalhando no seu projeto, como bonequinhos num escritório em pixel art.

**Abrir:** https://marlonrodler.github.io/office.ai/

## Como usar
1. Abra o link no **Chrome** ou no **Edge** (computador).
2. Clique em **Abrir projeto** e escolha:
   - a **pasta do projeto** (a que tem `.claude/agents`);
   - a **pasta `.claude`** do seu usuário (`C:\Users\SEU_USUARIO\.claude` ou `~/.claude`).
3. Clique em **Ligar escritório** e use o Claude Code normalmente.

Cada arquivo em `.claude/agents/` vira uma mesa. Quando o Claude Code chama um agente, o bonequinho dele entra, senta, trabalha e entrega o resultado ao Diretor.

## Privacidade
Tudo roda no seu navegador. A página só **lê** as pastas que você escolher; nada é enviado para a internet.

## Opcional: salas personalizadas
Crie `.claude/office.json` no projeto:
```json
{ "salas": [ { "nome": "Engenharia", "agentes": ["arquiteto", "desenvolvedor"] } ] }
```


## Novidades
- Virou um **bairro**: cada setor é uma casa, agentes moram na Vila, atravessam a rua na faixa, carros param para eles.
- Quem espera outro agente vai para o **Café**; sem trabalho, volta para casa.
- Botão **Telhados / Por dentro**.
- Botão **Ajuda** com o passo a passo.
- Pacote `empresa-ia.zip` (12 agentes) incluído para download.
