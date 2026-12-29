# MilWeb Video Studio

[English](README.md) | **Português**

[Release v0.7.0](https://github.com/rickjs2005/milweb-video-studio/releases/tag/v0.7.0) · [Changelog](CHANGELOG.md) · [MIT](LICENSE) · [![CI Python/FFmpeg na main](https://github.com/rickjs2005/milweb-video-studio/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/rickjs2005/milweb-video-studio/actions/workflows/ci.yml)

> **Tipo:** skill em português com análise local de referências, projetos de vídeo editáveis em HyperFrames, verificações FFmpeg e voz/legendas locais opcionais.

Uma skill em português para escolher a rede social, conduzir um briefing progressivo e criar conteúdo: posts, Pins, carrosséis ou vídeos com pesquisa, direção, roteiro, geração de cenas, edição, áudio e revisão. Feita para **Claude Code** e outros agentes compatíveis com o formato `SKILL.md`.

Serve tanto para um Reel de portfólio quanto para um tutorial longo, uma cena no Higgsfield ou uma correção pontual de montagem. O núcleo é independente de editor; os módulos orientam a escolha da ferramenta disponível.

## Comece aqui

| Quero… | Comece por | Requisitos |
| --- | --- | --- |
| Usar a skill para planejar ou produzir conteúdo | [Instalar no Claude Code](#instalar-no-claude-code) | Claude Code ou agente compatível; uso sujeito ao seu plano |
| Ver um vídeo renderizado sem agente | [Primeiro render: demo local de 10 segundos](docs/quickstart.md#pt-br) | Git, Python 3.10+, Node 22+, npm, FFmpeg/ffprobe |
| Produzir a partir de um vídeo existente | [Fluxo de produção por referência](skills/milweb-video-studio/references/reference-production.md) | Arquivo autorizado, seu novo conteúdo e ferramentas locais adequadas |

**Prova do fluxo local:** quadros a 4 segundos de dois renders reais do mesmo fixture editável. O segundo troca apenas texto e cor de destaque em `content.json`; não foram usadas mídias externas nem APIs pagas de IA.

![Quadros reais do demo: composição STUDIO em verde à esquerda, texto DEMO LAB personalizado com destaque azul à direita](docs/images/demo-preview.jpg)

Ambos os vídeos foram verificados com 10,000 s, 1080×1920, 30 fps e H.264/AAC em clone limpo da release no Linux; veja o [histórico de validação](docs/validation.md) para os limites dos testes. A demonstração sintética não é recriação de vídeo não inspecionado.

## Vídeo por referência — v0.7.0

Envie uma referência acessível e seu novo conteúdo. O agente analisa a mídia real, adapta a linguagem visual em uma nova composição, renderiza com as ferramentas disponíveis e revisa o resultado real. Edite as cenas em `composition.html.in` e o texto em `content.json`; `index.html` é gerado. O CLI local independe do Claude Code. Voz e ASR opcionais usam modelos locais de Kokoro ONNX/faster-whisper.

Veja o [fluxo de produção](skills/milweb-video-studio/references/reference-production.md). O demo local não exige APIs pagas de IA; internet é necessária para obter as dependências. As licenças das dependências são diferentes (inclusive a licença própria do GSAP), então não apresente o conjunto como 100% open source. Consulte [THIRD_PARTY.md](THIRD_PARTY.md).

## O que ela faz

- Pergunta a rede quando ela não foi informada e faz perguntas específicas aos poucos, sem repetir respostas.
- Investiga intenção, estilo, referência, ritmo, áudio e forma de mostrar o site antes de roteirizar ou editar.
- Separa vídeo vertical de captura mobile e respeita escolhas de enquadramento, legendas e texto, sem adições automáticas por rede.
- Diagnostica o que não agradou e o que preservar antes de refazer um vídeo.
- Coordena cinco especialistas: Pinterest, TikTok, Instagram, LinkedIn e YouTube Shorts, com briefing comum e propostas próprias.
- Trata vídeos longos como projetos independentes, com pesquisa, roteiro e timeline próprios.
- Estuda referências por trechos e compara amostras por critérios concretos, sem prometer superar um vídeo não verificado.
- Pesquisa referências atuais e distingue tendência observada de ideia autoral.
- Prioriza ideias e monta calendários conforme público, materiais, tempo e orçamento.
- Analisa métricas sem confundir tempo médio com retenção ou atribuir causas sem evidência.
- Adapta linguagem para Instagram, TikTok, LinkedIn, Pinterest, YouTube, Bilibili e outras redes.
- Planeja roteiro, shot list, ritmo, transições e captura real de sites.
- Prepara geração no Higgsfield com referências, continuidade, orçamento e limite de tentativas.
- Planeja recorte de apresentador, cenários virtuais em camadas, animação 3D e sites sendo montados na tela.
- Define uma prova curta do efeito de maior risco antes de renderizar uma produção complexa completa.
- Orienta montagem com Remotion, FFmpeg, Higgsedit ou o editor do projeto.
- Trabalha voz, trilha, SFX, legendas e revisão audiovisual.
- Preserva duração e escolhas do briefing, inclusive cenas contemplativas longas.

**A skill não instala um editor, não fornece créditos e não cria conexão automática com Higgsfield.** O agente precisa ter as ferramentas correspondentes. Sem elas, ainda pode pesquisar, dirigir, roteirizar e preparar os prompts.

## Instalar no Claude Code

Com Node.js/npm, use o instalador de skills na pasta do projeto onde pretende usá-la. A referência da release fixa a versão testada:

```bash
npx skills add rickjs2005/milweb-video-studio@v0.7.0 --skill milweb-video-studio -a claude-code
```

Revise a origem, o escopo e os alertas de auditoria antes de aprovar. O padrão aqui é local ao projeto; adicione `-g` só se quiser instalar para todos os projetos. O instalador externo permite listar a skill sem instalá-la: `npx skills add rickjs2005/milweb-video-studio@v0.7.0 --list`. Veja sua [documentação](https://github.com/vercel-labs/skills). Abra nova sessão do Claude Code e confirme se `/milweb-video-studio` é reconhecida. O teste isolado do instalador validou os arquivos, não uma sessão real do agente ou instalação no Windows.

### Alternativa manual no Windows / PowerShell

Na pasta onde você guarda seus repositórios:

```powershell
git clone --depth 1 --branch v0.7.0 https://github.com/rickjs2005/milweb-video-studio.git
if ($LASTEXITCODE -ne 0) { throw 'Falha ao clonar o repositorio.' }
$skillTarget = Join-Path $env:USERPROFILE '.claude\skills\milweb-video-studio'
if (Test-Path $skillTarget) { throw 'A skill ja existe. Compare as versoes antes de atualizar.' }
New-Item -ItemType Directory -Force (Split-Path $skillTarget) | Out-Null
Copy-Item -Recurse '.\milweb-video-studio\skills\milweb-video-studio' $skillTarget
```

### Alternativa manual no macOS / Linux

```bash
git clone --depth 1 --branch v0.7.0 https://github.com/rickjs2005/milweb-video-studio.git
mkdir -p ~/.claude/skills
if [ ! -e ~/.claude/skills/milweb-video-studio ]; then
  cp -R milweb-video-studio/skills/milweb-video-studio ~/.claude/skills/
else
  echo 'A skill já existe. Compare as versões antes de atualizar.'
fi
```

Para uso somente em um projeto, coloque a pasta da skill em `.claude/skills/milweb-video-studio/` dentro dele. Não copie a raiz inteira do repositório para a pasta de skills. Abra uma nova sessão se ela ainda não aparecer. Consulte o formato na [documentação do Claude Code](https://code.claude.com/docs/en/skills).

Se você já usa `milweb-video` ou `edicao-video-capcut`, mantenha os arquivos antigos enquanto compara as versões. Invoque esta skill pelo nome para testar; não é necessário apagar outras skills.

## Escolha da rede e perguntas progressivas

Comece com `/milweb-video-studio Quero criar conteúdo de um site meu.`

Sem uma rede definida, a skill pergunta: **“Para qual rede vamos criar: LinkedIn, Pinterest, Instagram, TikTok ou YouTube Shorts?”** A escolha da rede é apenas o início. Para vídeo, investiga objetivo, público, estilo visual, referências, ritmo, apresentação do site, áudio e materiais, uma pergunta por vez ou duas relacionadas. As perguntas são adaptadas ao que realmente falta; um briefing completo ou escolhas delegadas permitem avançar diretamente. Se você já informou algo, ela não pergunta de novo. Outros destinos, como YouTube e sites, continuam disponíveis.

| Rede | Posicionamento inicial para a MilWeb | Entregas possíveis |
|---|---|---|
| LinkedIn | Autoridade e conexões profissionais | Case, aprendizado, post, documento/carrossel ou vídeo |
| Pinterest | Portfólio visual e estética sofisticada | Pin, composição de telas, série visual ou vídeo |
| Instagram | Confiança, projetos e contato comercial | Reel, carrossel, Stories e legenda |
| TikTok | Personalidade, humor, bastidores e experimentos | Ideia, roteiro e vídeo adaptado ao público |
| YouTube Shorts | Descoberta e demonstração breve | Short com uma ideia completa |

São direções de marca, não garantias de desempenho. A pesquisa é adequada a cada destino: trends e formatos em Instagram/TikTok, discussões e cases no LinkedIn, buscas e referências visuais no Pinterest. Falta de acesso ou evidência deve ser declarada.

As cinco especialidades compartilham a skill. YouTube longo segue um projeto independente. Conteúdo estático não exige produção de vídeo; pedidos de planejamento não autorizam publicação ou geração paga.

## Agentes por rede no Claude Code

As definições estão em [.claude/agents](.claude/agents). São cinco agentes: `milweb-pinterest`, `milweb-tiktok`, `milweb-instagram`, `milweb-linkedin` e `milweb-youtube-shorts`. A skill principal coordena o briefing, as entregas e a revisão. Aciona apenas os canais pedidos, compartilha materiais e evita gravações/gastos duplicados.

Instale a skill primeiro. Os arquivos de agentes precisam estar em `.claude/agents/` do projeto em que você usa Claude Code, ou em `~/.claude/agents/` para todos os projetos. O comando de instalação da skill acima não instala esses agentes automaticamente. Ao usar Claude Code na raiz deste repositório clonado, os arquivos já estão na localização de projeto; em outro projeto, copie os cinco arquivos para a pasta correspondente, preservando arquivos existentes.

No Windows, após clonar o repositório e abrir PowerShell na raiz dele, a cópia global pode ser feita assim:

```powershell
$milwebAgentSource = Join-Path (Get-Location) '.claude\agents'
$milwebAgentTarget = Join-Path $env:USERPROFILE '.claude\agents'
$milwebAgentFiles = Get-ChildItem $milwebAgentSource -Filter 'milweb-*.md'
if ($milwebAgentFiles.Count -ne 5) { throw 'Esperados cinco agentes. Confira a pasta do repositorio.' }
foreach ($milwebAgentFile in $milwebAgentFiles) {
  if (Test-Path (Join-Path $milwebAgentTarget $milwebAgentFile.Name)) {
    throw 'Ja existe um agente com esse nome. Compare os arquivos antes de atualizar.'
  }
}
New-Item -ItemType Directory -Force $milwebAgentTarget | Out-Null
$milwebAgentFiles | Copy-Item -Destination $milwebAgentTarget
```

Essas instruções seguem a [documentação oficial de subagentes](https://code.claude.com/docs/en/sub-agents). Não incluem modelo fixo, permissões ampliadas ou publicação automática. A skill continua utilizável sem subagentes, aplicando os perfis sequencialmente e declarando esse modo. Instalação e execução no computador do usuário ainda precisam ser verificadas.

## Primeiro teste, sem geração paga de mídia

No Claude Code:

```text
/milweb-video-studio
Quero planejar um vídeo de 30 a 45 segundos para TikTok e Instagram Reels.
Tema: [o que quero mostrar]. Público: [quem quero alcançar].
Tenho estas gravações ou imagens: [descreva os materiais].
Pesquise referências recentes do meu nicho e explique o que conseguiu verificar.
Proponha a abertura, o roteiro por cena, os cortes, as legendas e o áudio.
Explique o que adaptar em cada rede e como avaliar o resultado.
Nesta etapa, entregue apenas o plano. Não gere mídia nem use serviços pagos.
```

Substitua os campos entre colchetes pelo seu contexto. A skill deve separar referências verificadas de hipóteses, propor uma timeline e respeitar os materiais disponíveis. Se não conseguir pesquisar uma rede, deve declarar a limitação. O teste não autoriza geração paga; o uso do agente continua sujeito ao seu plano. Veja outros [prompts de uso](examples/prompts.md) e os [critérios de avaliação](docs/validation.md).

Para um trabalho real, informe URL ou arquivos, objetivo, público, destino, duração e orçamento quando houver geração paga. Não envie tokens ou senhas no prompt.

## Módulos

| Arquivo | Papel |
|---|---|
| [SKILL.md](skills/milweb-video-studio/SKILL.md) | Escopo, fluxo, seleção de módulos e critérios centrais |
| `social-networks.md` | Escolha da rede, perguntas progressivas e cinco especialidades sociais |
| `creative-brief.md` | Direção criativa antes da edição e diagnóstico de insatisfação |
| `channel-agents.md` | Briefing comum, cinco especialistas e coordenação de execução |
| `reference-study.md` | Análise de trechos, plano de efeitos e comparação de qualidade |
| `long-form.md` | Episódios longos em projeto independente |
| `research.md` | Pesquisa e qualidade de evidência |
| `content-strategy.md` | Prioridades, formatos e calendário editorial |
| `performance.md` | Métricas, hipóteses e testes de conteúdo |
| `platforms.md` | Linguagem por destino e versões |
| `direction.md` | Roteiro, ritmo e transições |
| `footage.md` | Captura real e inventário de mídia |
| `higgsfield.md` | Geração, continuidade e orçamento |
| `compositing-vfx.md` | Recorte, camadas, cenários virtuais, 3D, construção de sites e prova curta |
| `editing.md` | Montagem, motion e motores |
| `audio.md` | Voz, música, efeitos e legendas |
| `quality.md` | Revisão técnica, perceptiva e editorial |
| `templates.md` | Briefing, shot list, fontes e QA |
| `sources.md` | Documentação e projetos de referência |

Os módulos ficam em `skills/milweb-video-studio/references/` e são carregados conforme a tarefa. Não há instalação automática de dependências nem hooks.

## Verificação técnica opcional

O script media_audit.py lê metadados e pode decodificar um vídeo local. Requer **Python 3.10+**, **ffprobe** e, para `--decode`, **ffmpeg** no PATH.

```bash
python skills/milweb-video-studio/scripts/media_audit.py final.mp4 --min-duration 25 --require-audio --decode
```

O resultado JSON não é aprovação estética: não confirma que a savana durou 25 segundos, que o som está bom ou que a transição funciona. Ele mede a duração global e verifica as condições técnicas solicitadas. Não altera a mídia e não usa a rede.

Para executar os testes locais, com os mesmos requisitos:

```bash
python -m unittest discover -s tests -v
```

## Escopo desta versão

Versão **0.7.0**: adiciona ferramentas executáveis para vídeo por referência: análise de eventos visuais e folhas de contato, projeto HyperFrames editável, snapshots/render, comparação por mapa de cenas, decode/loudness, TTS Kokoro ONNX opcional, transcrição faster-whisper e legendas embutidas por FFmpeg. Mantém os módulos sociais e os cinco agentes por canal. A adaptação visual e a revisão continuam sendo trabalho do agente; checks técnicos não comprovam fidelidade a uma referência inacessível. Dependências de navegador/HyperFrames e modelos de voz são instalados separadamente. Produção paga pelo Higgsfield permanece opcional e separada.

O conteúdo é original e usa projetos públicos como referências de estudo, sem incorporar seus arquivos. Veja [fontes](skills/milweb-video-studio/references/sources.md) e [licenças de terceiros](THIRD_PARTY.md).

## Contribuir

Abra uma issue com briefing anonimizado, comportamento observado, resultado desejado e versões das ferramentas. Para propor uma regra, explique seu contexto e exceções. Não envie vídeos privados, credenciais ou conteúdo de clientes sem autorização. Veja [CONTRIBUTING.md](CONTRIBUTING.md).

Os testes dos scripts rodam no [GitHub Actions](.github/workflows/ci.yml) no Ubuntu com Python 3.13 e FFmpeg. O CI verifica scripts locais, não o render completo, o agente ou Windows. Veja [o demo local](docs/quickstart.md#pt-br) para testar o render.

## Segurança

Não abra issues públicas para problemas de segurança. Veja [SECURITY.md](SECURITY.md).

## Licença

Licença [MIT](LICENSE) para os arquivos deste repositório. Serviços, ferramentas, modelos e mídias usados com a skill têm condições próprias. Projeto independente da MilWeb; não é produto oficial da Anthropic, OpenAI, Remotion ou Higgsfield.
