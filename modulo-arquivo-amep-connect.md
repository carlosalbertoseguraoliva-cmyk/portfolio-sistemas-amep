# Módulo de Arquivo no AMEP Connect

**Status:** ✅ Implantado em 2026 · **Meu papel:** idealização, requisitos, especificação funcional e proposta formal

> **Transparência:** o AMEP Connect é a plataforma institucional da AMEP e não é de minha autoria. Minha contribuição foi conceber, especificar e estruturar o módulo do Arquivo dentro dela.

## Contexto

Em 2026 a AMEP implantou o **AMEP Connect**, sistema institucional que integra os departamentos, centraliza informações e melhora a tramitação das demandas internas (Instrução Normativa nº 15/2025 – AMEP). O Arquivo mantinha controles paralelos, fora desse fluxo.

## Problema

- Solicitações, empréstimos e registros do Arquivo **descentralizados**.
- Pouca rastreabilidade e dificuldade de auditoria.
- Procedimentos dependentes de comunicações isoladas.

## O que eu fiz

1. **Identifiquei a necessidade** de integrar o Arquivo ao AMEP Connect, no lugar de manter controles paralelos.
2. **Propus formalmente** um CARD específico, com justificativa técnica encaminhada à CPAD.
3. Acompanhei a **aprovação**: lideranças competentes e, depois, o Diretor-Presidente.
4. **Estruturei a organização funcional** do módulo, com interface simples e objetiva.
5. Produzi os **artefatos de projeto**: especificação funcional (funcionalidades, controle de acesso, proteção de dados e questões técnicas em aberto para a TI), mockups visuais e desenho do layout do card, com seções de referência normativa e ciclo de vida documental.

## Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Solicitação de documentos e protocolos | Registro, acompanhamento e atendimento de consultas ao acervo institucional e ao Acervo Técnico, com resposta formal e histórico preservado |
| Controle de empréstimos | Registro e acompanhamento das movimentações de documentos e protocolos |
| Publicação de informações | Comunicados, orientações e informações aos servidores |
| Acesso aos sistemas institucionais | Links diretos para o eProtocolo e para o sistema do Acervo Técnico |
| Prestações de contas e relatórios | Relatórios das atividades do Arquivo e acompanhamento da evolução dos trabalhos |
| Referências normativas e procedimentos | Manuais, orientações técnicas e normas (leis federais e estaduais) |
| Repositório de documentos | Armazenamento e disponibilização de documentos das rotinas do Arquivo |
| Controle de acesso | Níveis de acesso conforme permissões institucionais e atribuições dos servidores |

## Fluxo de solicitação de documentos

```mermaid
flowchart TD
    A[Servidor registra a solicitação no módulo] --> B[Arquivo analisa a solicitação]
    B --> C{Atendimento possível?}
    C -- Sim --> D[Arquivo disponibiliza o documento ou protocolo]
    C -- Não --> E[Resposta formal com justificativa de indeferimento]
    B --> F[Pedido de informações complementares]
    F --> A
    E --> G{Solicitante contesta ou complementa?}
    G -- Sim --> B
    G -- Não --> H[Encerramento]
    D --> H
    H --> I[Histórico das comunicações e providências preservado no sistema]
```

## Especificação técnica

> Modelo conceitual derivado da especificação funcional do módulo. Descreve **o que o sistema precisa guardar e como se comporta**, independentemente da tecnologia usada pela equipe da plataforma.

### Entidades principais

| Entidade | Atributos conceituais |
|---|---|
| Solicitação | solicitante, objeto (documento ou protocolo), origem (acervo institucional ou Acervo Técnico), status, data de registro |
| Mensagem da solicitação | solicitação, autor (solicitante ou Arquivo), texto, justificativa (quando indeferida), data e hora |
| Empréstimo | item emprestado, solicitante, data de saída, data de devolução, status |
| Publicação | título, conteúdo, data, autor |
| Documento do repositório | título, arquivo, categoria (relatório, manual, norma), data de inclusão |
| Usuário e perfil | servidor, nível de acesso, permissões por funcionalidade |

### Máquina de estados da solicitação

```mermaid
stateDiagram-v2
    [*] --> Registrada
    Registrada --> EmAnalise
    EmAnalise --> AguardandoComplemento: Arquivo pede informações
    AguardandoComplemento --> EmAnalise: Solicitante complementa
    EmAnalise --> Atendida
    EmAnalise --> Indeferida: resposta com justificativa
    Indeferida --> EmReavaliacao: solicitante contesta
    EmReavaliacao --> EmAnalise
    Atendida --> Encerrada
    Indeferida --> Encerrada
    Encerrada --> [*]
```

### Requisitos não funcionais

| Requisito | Descrição |
|---|---|
| Rastreabilidade | Toda mensagem, resposta e providência fica registrada com autor e data, permitindo auditoria |
| Controle de acesso | Cada funcionalidade respeita o nível de acesso do servidor |
| Usabilidade | Interface simples e objetiva, compreensível sem treinamento |
| Integração | Links diretos para o eProtocolo e para o Acervo Unificado |
| Evolução | Estrutura aberta a melhorias conforme as demandas institucionais |

A especificação funcional completa também lista as **questões técnicas em aberto para a TI** e os requisitos de **proteção de dados**.

## Verificação no eProtocolo

A solicitação de criação do CARD do Arquivo foi formalizada no eProtocolo do Estado do Paraná:

- **Protocolo:** 26.578.826-2
- **Assunto:** proposta de criação do CARD do Arquivo no AMEP Connect, encaminhada à CPAD com justificativa técnica

**Como consultar**

1. Acesse o serviço [Consultar Protocolo Geral do Estado do Paraná](https://www.parana.pr.gov.br/servicos/Administracao/Protocolo/Consultar-Protocolo-Geral-do-Estado-do-Parana-PlNaQBNO).
2. No eProtocolo, abra o menu **Protocolo Geral → Consulta Protocolo**.
3. Informe o número do protocolo e pesquise.

A consulta mostra dados de cadastro, órgão de origem, interessados e andamentos. O conteúdo integral pode exigir cadastro prévio e **solicitação de acesso** ao órgão onde o protocolo está; o nível de acesso do protocolo é definido pela AMEP.

## Resultados

- Controles paralelos substituídos por **registros formalizados** no sistema institucional.
- **Rastreabilidade e possibilidade de auditoria** das movimentações e solicitações.
- **Integração** do Arquivo com os demais departamentos e diretorias.
- **Continuidade administrativa**: procedimentos e orientações em ambiente compartilhado.
- Estrutura preparada para melhorias futuras conforme as demandas institucionais.

## Evidências

**Card "Arquivo AMEP" na página inicial do AMEP Connect**, ao lado dos demais módulos institucionais.

![Página inicial do AMEP Connect com o card Arquivo AMEP em destaque](img/amep-connect-card-arquivo.png)

**Vista geral do módulo:** avisos, indicadores de empréstimos e solicitações, acesso ao acervo, ciclo de vida documental, referência normativa e apoio. Os itens com cadeado exigem liberação de acesso.

![Vista geral do módulo Arquivo AMEP](img/modulo-arquivo-visao-geral.png)

**Avisos, informações gerais e base legal.**

![Avisos e base legal do módulo Arquivo AMEP](img/modulo-arquivo-avisos.png)

## Competências aplicadas

Levantamento de requisitos · Especificação funcional · Prototipação · Desenho de fluxos · Controle de acesso · Trilha de auditoria · Gestão de mudança institucional
