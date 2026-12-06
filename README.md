# Vários Claudes trabalhando em time: Agent Teams em 4 passos

O Agent Teams é um recurso do Claude Code que coloca várias sessões do Claude trabalhando juntas no mesmo projeto. Uma sessão é o líder: divide o trabalho, distribui as tarefas e junta o resultado. Os outros são os teammates: cada um trabalha na sua parte e eles conversam entre si. Você também fala direto com qualquer um deles.

É recurso experimental e vem desligado. Aqui está como ligar sem queimar token, e 6 agentes prontos pra usar como teammates.

**Documentação oficial:** https://code.claude.com/docs/en/agent-teams

---

## Antes: time ou subagente?

| | Subagente | Time (Agent Teams) |
|---|---|---|
| Como trabalha | Faz a tarefa e devolve só o resumo pra você | Cada teammate é um Claude inteiro, com a própria memória da conversa |
| Conversa | Só com quem chamou | Os teammates conversam entre si |
| Custo | Menor | Bem maior: cada teammate é uma sessão separada |
| Use quando | Só o resultado importa | Eles precisam discutir, comparar e contestar um ao outro |

Bons usos de time: revisar um trabalho por três ângulos ao mesmo tempo, investigar um problema com várias hipóteses, cada um cuidando de uma parte separada de uma entrega.

Se a tarefa é em sequência, mexe sempre no mesmo arquivo ou um passo depende do outro, uma sessão só (ou subagente) resolve melhor.

---

## Passo 1. Liga só no projeto

Dentro da pasta do projeto, abra (ou crie) o arquivo `.claude/settings.local.json` e coloque:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

No settings global (`~/.claude/settings.json`), deixe desligado:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "0"
  }
}
```

Por quê: com o Agent Teams ligado, o Claude pode montar time sozinho, mesmo quando você não pediu. Ligado no global, isso vale pra qualquer projeto. O arquivo do projeto vence o global, então você liga só onde quer.

## Passo 2. Modo de exibição

No mesmo arquivo do projeto, acrescente o `teammateMode`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "teammateMode": "in-process"
}
```

`in-process` mostra todos os teammates dentro do seu terminal e funciona em qualquer terminal, inclusive no Windows. Já é o padrão; escrever deixa explícito.

Quer cada teammate num painel separado? Isso exige tmux ou iTerm2 (`"teammateMode": "auto"`). Detalhes na documentação.

## Passo 3. Pede o time do jeito certo

Diga o nome, a tarefa e os arquivos de cada um. Exemplo:

```
Cria um agent team com 3 teammates, todos com Sonnet:
- revisor: revisa a pasta src/api/
- testador: escreve testes em tests/
- docs: atualiza o README.md
Cada um só edita os próprios arquivos.
```

- **3 teammates pra começar.** A documentação recomenda de 3 a 5, e 3 focados costumam render mais que 5 espalhados.
- **Sonnet.** Custa menos e dá conta do trabalho de time.
- **Um dono por arquivo.** Dois teammates no mesmo arquivo: um sobrescreve o outro.

Se o Claude usar subagentes em vez de time, peça de novo dizendo explicitamente "agent team".

## Passo 4. Comanda o time

Os teammates aparecem num painel embaixo do prompt.

| Tecla | O que faz |
|---|---|
| Setas pra cima e pra baixo | Escolhe um teammate |
| Enter | Abre a conversa dele, e você manda mensagem direto |
| Esc | Tira a seleção. Dentro da conversa de um teammate, interrompe o que ele está fazendo |
| X | Para o teammate selecionado |
| Ctrl+T | Mostra e esconde a lista de tarefas |

---

## Gaste menos token

1. **Prompt de criação curto e focado.** Cada teammate já lê sozinho o CLAUDE.md, os MCPs e as skills do projeto. Não repita isso no pedido.
2. **Acompanhe pelo `/usage`.** No plano de assinatura ele mostra as barras de uso do plano e o que mais está consumindo.
3. **Encerre quem terminou.** Cada teammate gasta até sair. Peça pelo nome: "Pede pro revisor encerrar".

Para ter noção: a documentação fala em cerca de 7 vezes mais token que uma sessão comum quando o time trabalha em modo de planejamento. Por isso time pequeno, Sonnet e encerrar cedo.

## Execute certo

1. **Comece por revisão e pesquisa, não por código.** Revisar um trabalho, pesquisar uma ferramenta, investigar um problema. Mostra o valor do time sem a confusão de vários escrevendo ao mesmo tempo.
2. **Líder fazendo sozinho?** Às vezes ele começa a executar em vez de esperar. Mande: "Espera seus teammates terminarem antes de continuar."
3. **`/resume` não traz o time de volta.** Depois de retomar uma sessão, os teammates não voltam. Se o líder tentar falar com quem não existe mais, peça pra ele criar teammates novos.

---

## Os 6 agentes prontos

Estão na pasta `agentes/` deste guia. Cada um é um arquivo de agente do Claude Code.

| Agente | O que faz | Mexe em arquivo? |
|---|---|---|
| `arquiteto` | Desenha o plano antes de alguém construir: partes, ordem, quem faz o quê | Não, só lê e propõe |
| `investigador` | Pesquisa e levanta hipóteses, e tenta derrubar a dos colegas | Não, só lê |
| `testador` | Escreve e roda testes da parte dele | Sim, só nos arquivos de teste |
| `revisor-critico` | Revisa o que foi feito procurando erro, buraco e exagero | Não, só lê |
| `revisor-seguranca` | Revisa procurando senha exposta, dado sensível e permissão demais | Não, só lê |
| `criador-de-agentes` | Escreve novos agentes no mesmo formato, sob medida pro seu projeto | Sim, só em `.claude/agents/` |

### Como instalar

1. Copie os arquivos de `agentes/` para a pasta `.claude/agents/` do seu projeto (ou `~/.claude/agents/` pra valer em todos).
2. Abra o Claude Code na pasta e peça o time usando os agentes pelo nome:

```
Cria um agent team com 3 teammates usando os tipos de agente
investigador, revisor-critico e revisor-seguranca para revisar
a pasta src/. Cada um reporta o que achou. Não edite nada.
```

O teammate segue as instruções e as ferramentas do arquivo dele. Os mesmos arquivos também funcionam como subagentes comuns quando o Agent Teams está desligado.

---

## Ressalvas

- **É experimental.** Pode mudar a cada versão. Se algo aqui não bater com o que você vê, vale a documentação oficial.
- **Permissões:** cada teammate começa no mesmo modo de permissão do líder. Se o líder aprova tudo sozinho, os teammates também. Os pedidos de permissão deles aparecem na sessão do líder.
- **Um time por sessão**, e teammate não cria teammate. Só o líder comanda o time.
- **Comandos de sessão** (`/resume`, `/rewind`) não restauram os teammates.

---

## Uma empresa inteira no seu Claude

Pôr agentes trabalhando em time é a parte técnica. Fazer uma empresa rodar em cima deles pede método. Mostro como montar isso na aula:

https://analise.senseidevendas.com.br/aulasecreta?utm_source=github&utm_medium=readme&utm_campaign=reels-dwyn4
