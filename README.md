# Novo SUS

Protótipo de guia de atendimento para pronto atendimento, desenvolvido para o **Ideathon FIAP + Start by Alura 2026**.

O Novo SUS ajuda o paciente a saber como está a unidade, acompanhar a própria senha e entender para onde ir quando o fluxo muda. A demonstração é inspirada no **PA Vila Virgínia** (Ribeirão Preto – SP).

> **Todos os dados são simulados.** Senhas, estimativas de espera, planta e avisos de obra são fictícios e servem só para a demonstração. O projeto não está integrado a nenhum sistema da prefeitura nem do SUS.

## O problema

Quem chega pela primeira vez a um pronto atendimento precisa acompanhar várias telas de chamada, não sabe em que etapa está, quanto tempo pode levar, nem como chegar à sala certa. Quando o fluxo muda (exame, retorno ao consultório, obra ou manutenção), a orientação se perde.

## O que o protótipo mostra

- **Informações da unidade:** endereço, funcionamento, avisos e estimativas de espera (fictícias).
- **Acompanhamento da senha:** etapa atual, última chamada com horário, destino e tempo restante estimado.
- **Mapa esquemático com caminho em texto:** partida, destino e corredor, com o mesmo nome no app, no painel e nas placas.
- **Chamada única, dois canais:** a mesma chamada da equipe aparece no celular e no painel da sala de espera.
- **Quem está fora da unidade:** a opção "Estou fora da unidade" muda a instrução para o retorno pela entrada principal.
- **Chamada não atendida e rechamada:** a equipe registra a ausência e rechama a mesma senha.
- **Avisos de obra e manutenção:** no cenário de obra no raio-X, a chamada para o setor é suspensa em todos os canais e o paciente recebe a orientação de aguardar a equipe.
- **Impressos:** senhas e placas de exemplo para imprimir.
- **Acessibilidade:** alto contraste, texto maior, leitura em voz alta (português), estados indicados por texto e forma (não só por cor) e navegação por teclado.

## Como executar

O projeto é um **arquivo HTML único**, sem dependências e sem etapa de build.

Abra a [demonstração online](https://lcrow77l.github.io/novo-sus/) para experimentar o protótipo.

### Modo local (padrão)

1. Baixe [`index.html`](index.html).
2. Abra o arquivo no navegador.

O estado fica no `localStorage`, e abas do mesmo navegador se mantêm sincronizadas.

### Modo rede (tempo real entre dispositivos)

Neste modo o estado vem de um servidor de demonstração, e os controles da equipe enviam ações a ele. O servidor precisa:

- servir a página com a tag `<meta name="pp-demo-network">` injetada;
- expor `GET /demo/events` (Server-Sent Events, com os eventos `state` e `ping`);
- expor `POST /demo/event`, autenticado pelo cabeçalho `X-Demo-Key`.

A tela da equipe abre com a chave na URL: `#equipe=<chave>`.

> O servidor da demonstração **não está incluído neste repositório**.

## Roteiro da demonstração

Abra o menu **Demo** (canto da tela) e escolha **Lado a lado (gravação)** para ver paciente, equipe e painel juntos.

1. No app, toque em **Acompanhar minha senha** e informe `A023` (ou use o atalho de demonstração).
2. Na equipe, use **Chamar A023**. O celular e o painel mostram a mesma senha, destino e horário.
3. Use **Iniciar atendimento** e **Enviar à consulta**. Chame `A023` nos consultórios, inicie a consulta e use **Encaminhar ao raio-X**. Chame novamente para mostrar o destino nos dois canais.
4. Em **Demo › Cenário**, escolha **Obra no raio-X (simulação)**. A chamada para o raio-X é suspensa e o paciente é orientado a aguardar a equipe.
5. Marque **Estou fora da unidade** para ver a instrução de retorno pela entrada principal.
6. Em **Demo**, use **Simular dado indisponível** para ver a tela sem estimativas e **Reiniciar demonstração** para recomeçar.

Percursos disponíveis:

| Senha | Etapas |
|-------|--------|
| `A023` | Acolhimento → Consulta → Raio-X → Retorno → Encerramento |
| `B014` | Acolhimento → Consulta → Encerramento |

## Estrutura do código

Tudo está em `index.html`, organizado em blocos comentados:

- **CSS:** tokens de tema (`--z` controla o tamanho do texto), alto contraste, componentes, mapa, painel e impressão.
- **Dados da demonstração:** setores (`R`), senhas e percursos (`B`), fases (`PH`) e avisos (`NOTICES`).
- **Máquina de estados:** `transition()` aplica os eventos da equipe ao estado.
- **Sincronização:** `receive()` e `dispatch()` no modo rede.
- **Telas:** funções que devolvem HTML em string (`home`, `track`, `mapTab`, `a11y`, `staff`, `panel`, `printv`).
- **Renderização e áudio:** `render()` e a leitura em voz alta pela Web Speech API.

O JavaScript usa handlers inline (`onclick="go('map')"`), então os nomes das funções globais não devem ser renomeados sem atualizar os templates.

## Limitações

- Planta esquemática, sem escala e sem rota real. Em uma unidade real, o trajeto precisaria ser validado pela equipe.
- Não recebe notificações com a página fechada.
- Não tem integração com os sistemas da prefeitura.
- Não faz avaliação clínica nem classificação de risco. A prioridade de atendimento continua sendo decisão da equipe da unidade.
- A estimativa de espera é fictícia e, em um uso real, nunca deve ser motivo para adiar um atendimento de urgência.
