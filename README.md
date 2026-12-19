# DXM — Deux Ex Machina

**Autor e mantenedor:** `_lybyd0`  
**Versão da Skill:** 1.8.0  
**Runtime:** Python 3.10+ · SQLite · MCP · Docker/Caddy (implantação remota opcional)  
**Idioma principal:** pt-BR

> Uma arquitetura modular para coordenar trabalho assistido por IA com especialização explícita, memória documental persistente, roteamento explicável, execução controlada e validação baseada em evidências.

O DXM não é apenas um prompt ou uma coleção de personas. A distribuição combina três camadas: uma Skill que define o contrato operacional do assistente, um runtime Python que executa funções determinísticas e mantém estado persistente, e integrações para expor capacidades selecionadas por MCP. A linguagem simbólica do projeto — Metatron, Sávia, Akasha, Vislumbre, Gnogenêse e TRIONI — nomeia componentes e papéis operacionais; não representa agentes conscientes nem processos independentes por si só.

## Visão técnica

O projeto organiza uma sessão de trabalho em torno de quatro preocupações:

1. **Governança e especialização:** identificar o objetivo, recuperar especialidades pertinentes, dimensionar o trabalho e definir uma equipe mínima.
2. **Memória e proveniência:** persistir fatos, relações, eventos e resultados em estruturas locais, com classificação, origem e trilha de auditoria.
3. **Execução controlada:** encaminhar tarefas a handlers permitidos, workers com fila durável ou provedores explicitamente habilitados, respeitando limites e confirmações.
4. **Verificação e entrega:** validar schemas, integridade, artefatos e resultados; distinguir implementação, teste local, simulação e implantação real.

### Arquitetura em alto nível

```mermaid
flowchart TD
    U[Solicitação do usuário] --> S[Skill DXM / contrato operacional]
    S --> V[Vislumbre: recuperação lexical e ontológica]
    S --> G[Gnogenêse: estimativa heurística de complexidade]
    V --> M[Metatron: plano e integração]
    G --> M
    M --> R[Runtime Python / CLI]
    R --> A[Akasha: SQLite e auditoria]
    R --> T[TRIONI: fila, workers e scheduler]
    R --> B[Sávia: memória semântica e temporal]
    R --> P[Ressonância / Second Brain: providers autorizados]
    R --> X[MCP local stdio ou remoto HTTP]
    M --> E[Validação, evidências e entrega]
```

## Componentes

| Componente | Responsabilidade técnica | Implementação / evidência |
|---|---|---|
| **Skill DXM** | Define governança, modos, critérios de evidência, regras de delegação e fluxo de trabalho. | `SKILL.md` e `references/` |
| **Vislumbre Infinito Adaptativo** | Recupera especialidades por ontologia e perfis; a interpretação semântica final permanece sob revisão do modelo anfitrião. | `runtime/vislumbre.py`, `schemas/vislumbre-profiles.json` |
| **Gnogenêse Adaptativa** | Estima complexidade e propõe granularidade/checkpoints por heurísticas explicáveis. | `runtime/gnogenese.py` |
| **Metatron** | Consolida roteamento, contexto e planejamento; não executa trabalho apenas por produzir um briefing. | `runtime/metatron.py` |
| **Akasha** | Persistência local, integridade, eventos e trilha de auditoria baseada em SQLite. | `runtime/audit.py`, `runtime/dxm_runtime.py` e módulos de memória |
| **Sávia** | Recuperação contextual, relações, memória semântica e temporal. | `runtime/savia.py`, `runtime/semantic_memory.py`, `runtime/temporal_memory.py` |
| **TRIONI** | Fila durável, leases, heartbeat, retries limitados e agendamento executado por worker ativo. | `runtime/trioni.py`, `runtime/trioni_workers.py` |
| **Ressonância / Second Brain** | Delegação explícita a endpoints compatíveis, com política de provedores, limites, ledger e saída tratada como não confiável. | `runtime/resonance.py`, `runtime/second_brain.py`, `runtime/providers.py` |
| **MCP** | Ferramentas locais por stdio e endpoint remoto Streamable HTTP com allowlist e controles de autenticação/origem. | `runtime/dxm_mcp_server.py`, `runtime/dxm_mcp_http.py` |
| **Game Dev** | Especialidades para sistemas de jogo, ecologia, progressão, economia, narrativa ambiental, mercado e áudio; inclui simulações e Game Lab. | `game-dev/`, `references/34-*` a `36-*` |
| **Schemas e autorregistro** | Contratos JSON e mapa declarativo dos componentes do runtime. | `schemas/`, `runtime/self_model.py` |

## Modelo conceitual

O DXM separa **papel**, **executor** e **evidência**:

- Uma Persona é uma especialidade definida por escopo, responsabilidades, critérios e referências. Em uma conversa comum, é uma perspectiva coordenada pelo mesmo modelo; não é automaticamente um subagente independente.
- Metatron representa a função de coordenação e síntese. Um briefing é uma proposta de plano, não prova de execução.
- Akasha representa o repositório documental e o estado persistido. A memória só existe onde o banco e os arquivos estão efetivamente disponíveis.
- Vislumbre e Gnogenêse fornecem sinais explicáveis. Seus scores não são probabilidades nem substituem julgamento.
- TRIONI fornece execução de handlers cadastrados enquanto um processo worker está ativo. Não é um serviço de background universal nem um executor de shell arbitrário.
- Ressonância transfere somente o contexto necessário a provedores autorizados. Respostas externas permanecem não confiáveis até revisão.

Essa separação é intencional: o sistema não reivindica consciência, autonomia ilimitada, memória universal ou garantias que dependam do host.

## Segurança e limites operacionais

A implementação adota limites explícitos, em vez de presumir que uma Skill possa controlar o ambiente anfitrião:

- ferramentas MCP e mutações possuem gates separados;
- o servidor remoto expõe uma allowlist limitada de ferramentas;
- endpoints remotos dependem de política e variáveis de ambiente explicitamente habilitadas;
- segredos são lidos de variáveis de ambiente, não devem ser armazenados no repositório;
- operações com arquivos aplicam validação de caminho e bloqueios para arquivos sensíveis;
- saídas de provedores externos são marcadas como conteúdo não confiável;
- workers e scheduler só executam enquanto o processo correspondente está ativo;
- MCP remoto requer implantação real, TLS, DNS e configuração operacional; os arquivos Docker/Caddy não significam que um serviço público já esteja implantado.

A documentação de auditoria em `AUDITORIA-VALIDACAO-*.md` descreve o que foi implementado, testado localmente e o que permanece dependente do host ou de infraestrutura externa.

## Estrutura do repositório

```text
dxm-deux-ex-machina/
├── SKILL.md                    # Contrato operacional da Skill
├── runtime/                    # Runtime Python e CLI
├── tests/                      # Testes unitários e de integração local
├── scripts/                    # Instalador, validação, benchmarks e smoke tests
├── schemas/                    # Schemas e registros declarativos
├── references/                 # Especificações dos subsistemas
├── integrations/claude-code/   # Instruções e subagentes Claude Code
├── deploy/remote-mcp/          # Docker Compose, Caddy e configuração de exemplo
├── game-dev/                   # Simulações e materiais de desenvolvimento de jogos
├── benchmarks/                 # Dataset-template para avaliação de memória
├── examples/                   # Payloads e exemplos de configuração
└── research/                   # Pesquisa técnica e fontes
```

## Requisitos e instalação

- Python 3.10 ou superior para o runtime e os scripts.
- A maior parte do runtime utiliza a biblioteca padrão do Python.
- SQLite é usado para persistência local.
- Claude.ai/Claude Code são hosts-alvo da Skill; recursos como subagentes, execução de código e MCP dependem do produto, plano, permissões e configuração do host.
- Docker, Caddy, DNS e TLS são necessários somente para o caminho de MCP remoto descrito em `deploy/remote-mcp/README.md`.

Leia [`README-INSTALACAO.md`](README-INSTALACAO.md) para instalação, atualização e configuração detalhadas. Para Claude Code, o instalador está em `scripts/install_claude_code.py`.

## Validação

Validação estática:

```bash
python scripts/validate_package.py
```

Executar todos os módulos de teste isoladamente:

```bash
for test_file in tests/test_*.py; do
  module="tests.$(basename "$test_file" .py)"
  python -m unittest "$module" -q || exit 1
done
```

A distribuição atual contém 49 módulos/arquivos Python, 18 artefatos JSON, sete definições de subagentes Claude Code e 11 módulos de teste. Na revisão de publicação, o validador estático passou e os 11 módulos de teste passaram quando executados separadamente (174 testes no total). Os testes usam mocks e serviços locais; isso não comprova uma conta Claude conectada, um provedor remoto real ou implantação pública em produção.

## Versões e documentação

- `CHANGELOG.md` registra a evolução da distribuição.
- `UPDATE-*.md` descreve alterações por versão.
- `AUDITORIA-VALIDACAO-*.md` registra escopo testado, limitações e pendências.
- `MANIFEST.sha256` registra hashes dos arquivos da distribuição DXM. Após qualquer edição, regenere-o com o procedimento documentado antes de distribuir o pacote como release.

## Autoria

**`_lybyd0` — autor e mantenedor do projeto.**  
O nome DXM, sua nomenclatura conceitual e os módulos listados descrevem a arquitetura deste projeto. Referências a Claude, MCP, Ollama e outros serviços indicam plataformas e integrações-alvo, não uma declaração de autoria por esses fornecedores.

## DXM 1.9.0 — Arsenal + Expressão do Pensamento

A 1.9.0 adiciona leitura passiva de capacidades por interação, inventário de transportes e agentes verificados, orquestração proporcional, alocação um-para-um de Persona focal por agente, propostas de Avatar efêmero para lacunas de especialidade e validação de retornos antes da síntese. O contrato é agnóstico de provedor, mas dispatch real exige adaptador do host (Browser UI, subagentes nativos, MCP, A2A, API ou inferência local). Nenhuma Skill pode, sozinha, autenticar ou controlar sete contas externas.

O pacote completo 1.9.0 inclui runtime, schemas, hooks, testes e auditoria. Claude Code pode instalar o hook UserPromptSubmit; outros hosts dependem de hook ou integrador equivalente. Consulte UPDATE-1.9.0.md, AUDITORIA-VALIDACAO-1.9.0.md e references/39-arsenal-capability-discovery.md / references/40-expressao-do-pensamento.md.