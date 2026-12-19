# Arsenal — descoberta passiva de capacidades

## Contrato

Arsenal é a camada de percepção do host. Deve rodar no início de cada interação quando o host oferecer hook, middleware ou execução da Skill. O scan é somente leitura: não faz login, navegação, DNS, HTTP, chamada a modelo, inspeção de cookies, instalação ou mutação do Akasha.

## Manifesto

Caminho padrão: `.dxm/arsenal/host-manifest.json`. O adaptador do host escreve uma fotografia curta da sessão contendo timestamp, capacidades disponíveis, agentes, transportes, status de verificação, quota e evidência não sensível. Nunca armazenar senha, token, cookie, API key ou histórico integral.

## Freshness e despacho

- Manifesto fresco: observado nos últimos 120 segundos.
- Agente dispatchable: status `available`, `verified_this_turn=true`, capacidades exigidas satisfeitas e adaptador de transporte do host disponível.
- Browser UI também exige `session_verified=true` nesta interação.
- Quota `exhausted` ou `blocked`, login pendente, sessão expirada, CAPTCHA, bloqueio administrativo ou adaptador ausente impedem despacho.
- `declared` e `conditional` são informação, não autorização para executar.

## Transportes portáveis

`browser_ui`, `native_subagent`, `mcp`, `a2a`, `api` e `local`. O modelo de capacidades é comum; o transporte efetivo depende do adaptador fornecido pelo produto anfitrião. Uma Skill não cria por si só sessão, ferramenta ou autorização.

## Integrações

Claude Code pode usar `UserPromptSubmit` para injetar o snapshot em cada turno. Outros hosts podem usar middleware, hooks de prompt ou executar a consulta pela Skill. Se não houver mecanismo automático, declarar a limitação; não afirmar que o Arsenal rodou passivamente em produto que não oferece esse ponto de integração.

## Comandos

```bash
python runtime/dxm_runtime.py arsenal scan --workspace . --task "<tarefa>"
```

A ausência de manifesto significa `unknown`; nunca assumir que os sete agentes estão disponíveis por estarem listados em um template.