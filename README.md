# Blackboard MCP

Conecte um assistente compatível com MCP ao Blackboard Ultra **no seu computador**. Consulte disciplinas, materiais, atividades, prazos e avisos sem enviar cookies ao projeto ou a um servidor central.

> **Importante: duas ferramentas podem criar conteúdo no Blackboard.** `send_course_message` pode enviar uma mensagem para a caixa de outra pessoa; `submit_assignment` pode entregar um arquivo e consumir uma tentativa. Ambas ficam em prévia por padrão (`confirm=false`) e só escrevem com `confirm=true`; a ação confirmada é irreversível. Revise exatamente o destinatário/texto ou o arquivo/plano antes de aprovar. As demais ferramentas consultam ou atualizam dados locais, autenticam a sessão ou baixam material localmente.

## Comece

Requisitos: macOS ou Linux, Python 3.11 ou mais recente (gerenciado pelo `uv`), Google Chrome e um cliente MCP, como Claude Desktop, Claude Code ou Codex. A instalação atual é pelo código-fonte; não instale um pacote de terceiros homônimo.

1. Instale o `uv` pelo instalador oficial e reabra o Terminal:

   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   uv --version
   ```

2. Clone o projeto e execute a configuração interativa:

   ```bash
   git clone https://github.com/Lucasdoreac/blackboard-mcp.git ~/blackboard-mcp
   cd ~/blackboard-mcp
   uv run blackboard-mcp setup
   ```

   `setup` exige a URL HTTPS da instituição e um nome de perfil. O código traz a UDF (`https://bb.cruzeirodosulvirtual.com.br`) como URL padrão de perfil, mas o assistente de configuração ainda pede que você informe o endereço; digite o da sua instituição. O comando abre o Chrome para login/MFA. **Mantenha essa janela aberta enquanto usar o projeto:** leituras de página dependem dessa sessão.

3. Confira o acesso com uma consulta de leitura:

   ```bash
   uv run blackboard-mcp courses --profile NOME_DO_PERFIL
   ```

   Substitua `NOME_DO_PERFIL` pelo que você escolheu. Para reconectar depois, use `uv run blackboard-mcp login --profile NOME_DO_PERFIL`.

## Conectar ao cliente MCP

Use o caminho completo do `uv` (`which uv`) e o caminho da pasta clonada. Exemplo para Claude Desktop — substitua `SEU_USUARIO` e `NOME_DO_PERFIL`; preserve outros servidores já configurados em `mcpServers`:

```json
{
  "mcpServers": {
    "blackboard": {
      "command": "/Users/SEU_USUARIO/.local/bin/uv",
      "args": [
        "--directory", "/Users/SEU_USUARIO/blackboard-mcp",
        "run", "blackboard-mcp", "serve", "--profile", "NOME_DO_PERFIL"
      ]
    }
  }
}
```

No Linux, troque `/Users/SEU_USUARIO` por `/home/SEU_USUARIO`. Salve e reinicie completamente o Claude Desktop. Para Claude Code, o comando documentado pelo projeto é:

```bash
claude mcp add blackboard -- uv --directory ~/blackboard-mcp run blackboard-mcp serve --profile NOME_DO_PERFIL
```

Em outros clientes, configure o mesmo comando e argumentos. `serve` por stdio é o modo recomendado. `serve-http` é uma opção avançada por socket Unix autenticado; não a exponha à rede.

## O que você pode fazer

| Área | Exemplos de ferramentas | O que fazem |
|---|---|---|
| Disciplinas | `list_terms`, `list_courses`, `register_course`, `list_registered_courses` | Consultam períodos e cursos; registram cursos acessíveis que não aparecem nos cartões. |
| Materiais | `list_course_content`, `list_course_tree`, `sync_course`, `sync_available_courses` | Consultam ou sincronizam localmente a estrutura dos cursos. |
| Atividades | `list_assessments`, `get_assessment`, `list_course_activities`, `submission_status` | Consultam enunciados, prazos e estado da entrega; não abrem tentativa. |
| Estudo e avisos | `list_answered_assessments`, `read_open_attempt`, `read_assessment_attachment`, `list_announcements` | Leem tentativas já respondidas/abertas, imagens e avisos. Não iniciam uma tentativa. |
| Mensagens | `list_instructors`, `list_conversations`, `read_conversation` | Consultam professores e conversas existentes. `send_course_message` pode enviar uma mensagem, mas exige aprovação explícita. |
| Documentos e vídeos | `list_course_documents`, `list_video_descriptions`, `list_video_transcripts` | Leem texto das páginas, descrições de acessibilidade e legendas já disponíveis. |
| Arquivos | `download_content`, `archive_declared_pdfs`, `list_downloads`, `read_download_chunk` | Baixam materiais pedidos para armazenamento privado local e leem cópias verificadas em blocos limitados. |

A leitura não inicia tentativa de avaliação, altera nota ou apaga conteúdo. Para **entregar** uma atividade, `submit_assignment` mostra o plano primeiro; só envia com confirmação explícita e pode consumir uma tentativa. Não use como teste.

## Privacidade e segurança

- Configuração, sessão e arquivos baixados ficam por padrão em `~/.local/share/blackboard-mcp/`; não compartilhe nem sincronize essa pasta publicamente.
- O programa usa a sessão local para acessar a instituição. O projeto não oferece conta central nem telemetria declarada; o navegador ainda se comunica com o Blackboard para cumprir as ações aprovadas.
- Use apenas sua própria conta e respeite as regras da instituição. O programa não contorna login, MFA ou permissões.
- Antes de abrir uma issue, `uv run blackboard-mcp doctor --profile NOME_DO_PERFIL` faz um diagnóstico local: não abre o Chrome nem chama o Blackboard. Não inclua senhas, MFA, cookies, capturas com dados pessoais ou URLs temporárias em issues.
- Se quiser experimentar o guia visual, abra `index.html`. Ele é um protótipo local: missões e progresso ficam apenas no armazenamento local do navegador; não se conecta ao Blackboard nem envia dados.

## Atualizar e testar

```bash
cd ~/blackboard-mcp && git pull
uv run --frozen pytest -q
```

O comando de testes usa os testes do repositório; ele não substitui uma revisão da instalação no seu Mac. Não execute `setup`, `login`, `courses` ou qualquer ação de escrita como parte de uma verificação automatizada sem a conta e a autorização apropriadas.

## Diagnóstico rápido

| Problema | Próxima verificação |
|---|---|
| `uv: command not found` | Feche e reabra o Terminal; se necessário, repita a instalação oficial do `uv`. |
| A sessão expirou | Rode `uv run blackboard-mcp login --profile NOME_DO_PERFIL` e conclua o login no Chrome. |
| Disciplina ausente | Algumas disciplinas não aparecem nos cartões; registre apenas uma disciplina acessível e confirmada com `uv run blackboard-mcp register-course --profile NOME_DO_PERFIL --course-id ID --title "Nome"`. |
| Cliente não encontra o MCP | Confira os caminhos completos de `uv` e da pasta e reinicie o cliente. |
| Chrome não inicia | Confira se o Google Chrome está instalado; o código também aceita `BLACKBOARD_CHROME_PATH`. |
| Login bloqueado pela instituição | Não tente contornar a proteção; consulte o suporte da instituição. |

## Documentação e licença

- [Arquitetura](docs/ARCHITECTURE.md) · [Segurança](SECURITY.md) · [Contribuição](CONTRIBUTING.md) · [Decisões de desenho](docs/DECISIONS.md)
- [Licença MIT](LICENSE).

Issues e código-fonte: [github.com/Lucasdoreac/blackboard-mcp](https://github.com/Lucasdoreac/blackboard-mcp).
