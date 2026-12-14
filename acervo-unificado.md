# Acervo Unificado

**Status:** ✅ Em uso · 🔄 melhorias em desenvolvimento · **Meu papel:** administrador, usuário-chave e proponente de melhorias

> **Transparência:** o sistema foi concebido pela CPAD da AMEP e desenvolvido pelo Departamento de Inteligência Geográfica (DIG). Minha contribuição foi funcional: operar o sistema como administrador, definir regras de triagem e registro, identificar lacunas e estruturar as melhorias em conjunto com o responsável pelo desenvolvimento.

## Contexto

O sistema dá acesso ao banco de dados dos registros do Acervo Técnico da AMEP e permite continuar registrando novos documentos, mantendo o padrão de numeração sequencial já adotado. O acervo reúne:

| Tipo | Prefixo |
|---|---|
| Livros | TT |
| Mapas | CT |
| Projetos de Arquitetura (PROJAR) | PR |
| Projetos de Engenharia (PROJEN) | PE |

Os usuários buscam documentos filtrando por autor, título, ano, palavras-chave e outros campos. O sistema também apoia o objetivo de digitalizar o acervo e disponibilizá-lo no servidor da instituição.

## Regras de negócio que estruturei

```mermaid
flowchart TD
    A[Documento a registrar] --> B{Trata da competência institucional da AMEP para o Paraná?}
    B -- Não --> C[Guardar disponível para doação]
    B -- Sim --> D{Já existe no acervo físico ou digital?}
    D -- Sim --> E[Não duplicar o registro]
    D -- Não --> F{Versão digital disponível na web?}
    F -- Sim --> G[Baixar o documento e registrar no Acervo Unificado<br/>Físico fica disponível para doação]
    F -- Não --> H[Registrar como documento físico<br/>em caixa padronizada de 0,14 m/l]
```

## Melhorias propostas

| Requisito | Problema que resolve |
|---|---|
| Edição de cadastros | Corrigir informações inconsistentes ou completar dados ausentes |
| Exclusão de registros, quando necessária | Remover registros indevidos |
| Histórico automático de operações e alterações | Rastreabilidade e auditoria |
| Relatórios gerenciais com filtros, impressão e exportação em CSV | Monitorar, controlar e contabilizar a produção de cadastros |

## Especificação técnica

> Modelo conceitual derivado das regras e melhorias que estruturei. Descreve o que o sistema precisa guardar e como se comporta, independentemente da tecnologia usada pelo DIG.

### Entidades principais

| Entidade | Atributos conceituais |
|---|---|
| Registro do acervo | ID, nº de chamada, tipo (livros, mapas, Projar, Projen), título, autor, ano, conteúdo, assunto, palavras-chave, local, setor, status |
| Histórico de alterações | ação (criação, edição, exclusão), schema, usuário, data e hora (horário de Brasília) |
| Usuário e perfil | servidor, perfil (administrador ou consulta) |

### Regra de triagem em pseudocódigo (estilo Python)

```python
def triar_documento(doc):
    if not doc.trata_competencia_institucional_no_parana:
        return "guardar_para_doacao"

    if existe_no_acervo(doc):            # físico ou digital
        return "nao_duplicar_registro"

    if versao_digital_na_web(doc):
        baixar_e_registrar(doc)          # registro no Acervo Unificado
        return "registrado_digital__fisico_para_doacao"

    registrar_como_fisico(doc, caixa_m_l=0.14)   # caixa padronizada
    return "registrado_fisico"
```

### Requisitos das melhorias

| Requisito | Critério de aceite |
|---|---|
| Edição de cadastros | O administrador altera um registro existente e a alteração é gravada |
| Exclusão controlada | O administrador exclui um registro e a exclusão fica registrada |
| Histórico automático | Toda criação, edição ou exclusão gera uma entrada no histórico, sem ação manual; a tela filtra por ação, schema, usuário e período e mostra totais por tipo de ação |
| Relatório gerencial | O relatório lista novos registros e alterações, aceita filtros, pode ser impresso e exportado em CSV |

## Perfis de acesso

Minha conta é de **Administrador**, por ser quem realiza os registros, cadastros e arquivamentos no sistema. Os demais servidores usam o sistema para consulta.

## Resultados e pendências

- As melhorias foram levantadas, estruturadas e propostas em conjunto com o responsável pelo desenvolvimento.
- A geração de relatórios **ainda está em desenvolvimento**; os números de cadastros de 2026 serão incluídos aqui quando o relatório estiver disponível.

## Evidências

**Consulta unificada dos acervos:** tela inicial com os quatro tipos de acervo (Livros, Mapas, Projar e Projen).

![Consulta unificada dos acervos](img/acervo-cadastro.png)

**Cadastro e edição:** consulta de livros com filtros de busca e botões de cadastrar e editar.

![Consulta de livros com os botões Cadastrar e Editar](img/acervo-edicao.png)

**Histórico de alterações e relatórios:** filtros por ação, schema, usuário e período, totais por tipo de ação e opções de imprimir e exportar CSV.

![Histórico de alterações com impressão e exportação em CSV](img/acervo-relatorio.png)

## Competências aplicadas

Levantamento de requisitos · Regras de negócio · Administração de sistema · Controle de duplicidade · Qualidade de dados · Relatórios gerenciais e exportação CSV
