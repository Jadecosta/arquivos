# Codex — Pacote de Documentação Viva

Este diretório contém um gerador de pacote Markdown para engenharia reversa, recuperação de conhecimento e documentação viva de projetos existentes.

## Proteção do projeto

O modo padrão é `EXTERNAL_READ_ONLY`:

```text
/workspace/
├── projeto-atual/                 # somente leitura
└── projeto-atual-knowledge/       # documentação gerada
```

O gerador não analisa nem altera o seu projeto. Ele cria apenas o **kit operacional** que será entregue ao Codex. O `MASTER_PROMPT.md` gerado ordena que o Codex leia o repositório de origem sem escrever nele.

## Como gerar

No Windows:

```powershell
py generate_pack.py
```

No Linux/macOS:

```bash
python3 generate_pack.py
```

Serão criados:

```text
codex-documentacao-viva-pack/
codex-documentacao-viva-pack.zip
```

## Conteúdo gerado

- `MASTER_PROMPT.md`;
- 22 fases detalhadas, da preparação à validação cruzada;
- modo `EXTERNAL_READ_ONLY`;
- recuperação da arquitetura e do conhecimento implícito;
- agentes especializados;
- templates de funcionalidades e documentos compartilhados;
- checklists e quality gates;
- padrões de nomenclatura;
- relatórios técnicos, executivos e de auditoria;
- diagramas Mermaid;
- esquema, proveniência, confiança e ingestão para Graphiti;
- scripts de snapshot e validação documental;
- fluxo de atualização contínua da documentação viva.

## Uso com o Codex

1. Gere o pacote.
2. Coloque a pasta gerada ao lado do projeto que será analisado.
3. Abra o projeto no Codex.
4. Cole o conteúdo de `MASTER_PROMPT.md`.
5. Defina:

```text
SOURCE_REPOSITORY=<caminho absoluto do projeto>
DOCUMENTATION_OUTPUT=<caminho absoluto fora do projeto>
SAFE_MODE=EXTERNAL_READ_ONLY
CURRENT_PHASE=00
```

6. Execute uma fase por vez.
7. Revise o relatório e autorize a próxima fase.

## Observação sobre páginas

A quantidade de páginas varia conforme fonte, margens e renderizador Markdown. O gerador cria documentos autossuficientes, com procedimentos, perguntas, matrizes, checklists, critérios e prompts por fase, visando aproximadamente 250–400 páginas quando consolidados em formato A4.