# DXM 1.9.0 — Arsenal e Expressão do Pensamento

**Data:** 19 de dezembro de 2026  
**Base:** DXM 1.2.0 + Árvore Expandida; runtime SQLite 1.5.0/schema 4.  
**Mudança:** descoberta passiva de capacidades, orquestração distribuída e validação de handoffs. Sem migração do Akasha.

## Arsenal

- Inventário read-only de componentes DXM, ferramentas, agentes, modelos, transportes, sessão e quota.
- Manifesto do host: `.dxm/arsenal/host-manifest.json`.
- Evidência expira após 120 segundos; agente precisa de `verified_this_turn=true`; Browser UI exige `session_verified=true`.
- Transportes: Browser UI, subagente nativo, MCP, A2A, API e inferência local.
- Sem probes de rede, login, scraping, leitura de credenciais ou execução externa no scan passivo.

## Expressão do Pensamento

- Decomposição em vagas/domínios e alocação máxima um-para-um entre agentes e Personas focais.
- Uma Persona focal e uma responsabilidade primária por agente.
- Ativação proporcional: pedido explícito ou complexidade/transversalidade suficiente, desde que existam ao menos dois agentes verificados e compatíveis.
- Padrões: até 7 agentes, 3 paralelos e 2 rodadas; limites máximos configuráveis.
- Lacuna de especialidade gera proposta de Avatar efêmero; Persona permanente exige evidência e aprovação do Criador.
- Pacotes de handoff isolados; retornos externos validados estruturalmente e sempre tratados como não confiáveis até revisão.

## Integração

Metatron continua coordenador e responsável pela síntese. O runtime gera planos e handoffs; dispatch real depende de adaptador de transporte fornecido pelo host. A Skill não autentica nem controla automaticamente contas de outros provedores.

## Validação local

Validador estático: 54 arquivos Python, 24 JSON, 7 subagentes e 113 caminhos referenciados. Os 12 módulos de teste passaram individualmente (194 testes). A execução agregada excedeu o limite global da ferramenta, então os módulos foram verificados separadamente.

## Limites

Não houve teste com as sete contas reais, benchmark comparativo de modelos, chamada de API externa, login automatizado ou instalação completa do hook em uma sessão Claude Code autenticada. O contrato é agnóstico de provedor, mas cada host precisa implementar o adaptador correspondente.