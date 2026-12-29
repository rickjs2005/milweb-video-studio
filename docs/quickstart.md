# First render / Primeiro render

[English](#english) · [Português (PT-BR)](#pt-br) · [Common commands / Comandos](#commands)

## English

This is the shortest executable test of [v0.7.0](https://github.com/rickjs2005/milweb-video-studio/releases/tag/v0.7.0), without running Claude Code, connecting a social account or using paid AI APIs. The fixture has original synthetic visuals and sound, not client footage.

First, follow [the common commands](#commands). The original output is `videos/quick-start/renders/quick-start.mp4`. Then use the [custom content example](../examples/content-demo.json) and produce a second MP4 under a different name. Changing the text/color does not require replacing the template.

What to look for: both MP4s should be 10 seconds, 1080×1920 at 30 fps, with video and audio. At 4 seconds you should see the title and card; near the end, the brand mark and CTA. Review the video itself, not just the checks. The output uses a few fixed Portuguese labels.

![Actual frames at 4 seconds, original STUDIO on the left and customized DEMO LAB on the right](images/demo-preview.jpg)

If you wanted the skill rather than a technical demo, follow [the Claude Code installation guide](../README.md#install-in-claude-code). Agent usage may have its own subscription cost. The optional speech/ASR stack and paid media services are not required here.

## PT-BR

Este é o teste executável mais direto da [v0.7.0](https://github.com/rickjs2005/milweb-video-studio/releases/tag/v0.7.0), sem rodar Claude Code, conectar rede social ou usar APIs pagas de IA. O fixture possui imagens e áudio sintéticos originais, não material de cliente.

Siga [os comandos comuns](#commands). O vídeo original será `videos/quick-start/renders/quick-start.mp4`. Depois, use o [exemplo de conteúdo personalizado](../examples/content-demo.json) e produza um segundo MP4 com outro nome. A troca de texto/cor não exige substituir o template.

Confira: ambos os MP4s devem ter 10 segundos, 1080×1920 a 30 fps, com vídeo e áudio. Por volta dos 4 segundos deve aparecer o título e o cartão; perto do fim, a marca e o CTA. Revise o vídeo em si, não apenas os checks.

Se a intenção era instalar a skill, e não só testar o renderizador, siga [a instalação no Claude Code](../README.pt-BR.md#instalar-no-claude-code). O uso do agente pode ter custos/limites do seu próprio plano. Voz/ASR opcionais e geração paga não são necessários.

## Commands

**Requirements / Requisitos:** Git, Python 3.10+, Node 22+, npm, FFmpeg/ffprobe on PATH. Initial downloads need internet. Use an isolated local directory, without client files or real credentials.

Run in an empty working directory / Execute em uma pasta local vazia:

```bash
git clone --depth 1 --branch v0.7.0 https://github.com/rickjs2005/milweb-video-studio.git
cd milweb-video-studio
```

The exact release tag predates this guide and the convenience JSON file; reproduce the small values shown in [Customize](#customize) in the generated content file. Never run commands copied from unknown sources.

A tag da release é anterior a este guia e ao JSON de conveniência; copie os valores em [Customize](#customize) para o arquivo gerado. Não execute comandos de fontes desconhecidas.

Optional HyperFrames telemetry opt-out, before installing its browser / Opcional, desativar telemetria do HyperFrames antes de preparar navegador:

```powershell
# Windows PowerShell
$env:HYPERFRAMES_NO_TELEMETRY = "1"
```

```bash
# macOS / Linux
export HYPERFRAMES_NO_TELEMETRY=1
```

Use `python3` instead of `python` if your operating system requires it. Run / Execute:

```bash
python skills/milweb-video-studio/scripts/studio.py doctor
python skills/milweb-video-studio/scripts/studio.py new videos/quick-start --demo
npm --prefix videos/quick-start install --no-audit --no-fund
node videos/quick-start/node_modules/hyperframes/bin/hyperframes.mjs browser ensure
python skills/milweb-video-studio/scripts/studio.py check videos/quick-start
python skills/milweb-video-studio/scripts/studio.py render videos/quick-start --name quick-start.mp4 --quality draft --workers 1
python skills/milweb-video-studio/scripts/studio.py verify videos/quick-start/renders/quick-start.mp4 --duration 10 --require-audio --out videos/quick-start/renders/qc.json
python skills/milweb-video-studio/scripts/studio.py analyze videos/quick-start/renders/quick-start.mp4 --out videos/quick-start/analysis/first-review --sample-fps 4 --max-events 4
```

The demo creates an editable project; open the MP4, `analysis/first-review/contact-sheet.jpg` and `analysis/first-review/review.html` for review. The first installation may download a browser and npm packages. If a tool is missing, fix it before continuing; do not skip warnings or reuse someone else's credentials. On reruns, pick fresh output names/directories instead of overwriting prior analysis.

O demo cria um projeto editável; abra o MP4, a folha de contato e a página de revisão. A primeira instalação pode baixar navegador e pacotes npm. Se uma ferramenta estiver faltando, corrija antes de continuar; não ignore alertas ou reutilize credenciais de terceiros. Para repetir, escolha nomes/diretórios novos sem sobrescrever análises antigas.

## Customize

Save a backup of `videos/quick-start/content.json`. In that file, set these values (also available as [JSON](../examples/content-demo.json)) and save UTF-8:

Salve uma cópia do `content.json` original. No arquivo do projeto, use os valores de exemplo e grave com UTF-8:

```json
{
  "brand": "DEMO LAB",
  "eyebrow": "PRIMEIRO RENDER",
  "headline": "Seu primeiro\nvídeo editável.",
  "product": "Projeto de teste",
  "detail": "Texto próprio. Sem API paga.",
  "cta": "Edite. Rode. Compare.",
  "accent": "#8dd7ff"
}
```

```bash
python skills/milweb-video-studio/scripts/studio.py check videos/quick-start
python skills/milweb-video-studio/scripts/studio.py render videos/quick-start --name quick-start-variant.mp4 --quality draft --workers 1
python skills/milweb-video-studio/scripts/studio.py verify videos/quick-start/renders/quick-start-variant.mp4 --duration 10 --require-audio --out videos/quick-start/renders/qc-variant.json
python skills/milweb-video-studio/scripts/studio.py compare videos/quick-start/renders/quick-start.mp4 videos/quick-start/renders/quick-start-variant.mp4 --out videos/quick-start/analysis/comparison
```

The comparison uses normalized temporal sampling, not proof of equivalent motion. Edit `composition.html.in` for new animations or layout; `index.html` is generated. The demo's 10-second portrait template is a synthetic fixture, not a universal reference-matching engine.

A comparação usa amostras temporais normalizadas: não prova movimento equivalente. Edite `composition.html.in` para mudar animações/layout; `index.html` é gerado. O demo em 9:16 e 10 segundos é um fixture sintético, não um motor que recria qualquer referência automaticamente.

## Troubleshooting / Diagnóstico

| Symptom / Sintoma | Next step / Próximo passo |
| --- | --- |
| `core_ready=false` | Check Python and FFmpeg/ffprobe PATH / conferir ferramentas e PATH |
| Node/npm or browser missing | Verify Node 22+, run npm install, then browser ensure / confira Node e instalação do navegador |
| Existing project/analysis output | Choose a new path; preserve originals / escolha novo caminho |
| Layout issue or warnings | Inspect the actual frame, shorten text, revisit composition / revise quadro, texto e composição |
| Agent only gave a plan | Specify render and local tools, or use the CLI directly / peça render e ferramentas locais ou use o CLI |

Report a problem with versions, redacted command/error, expected vs actual result and visual timestamp where relevant. See [CONTRIBUTING](../CONTRIBUTING.md) and the [issue form options](https://github.com/rickjs2005/milweb-video-studio/issues/new/choose). Security problems go through [SECURITY](../SECURITY.md), not public issues.

Ao reportar problema, inclua versões, comando/erro sanitizados, resultado esperado/observado e timestamp visual se relevante. Não envie material de clientes, cookies, caminhos privados, tokens ou contas reais. As pastas de projeto local e mídia do exemplo são ignoradas no clone atualizado; mantenha arquivos sensíveis fora de qualquer repositório público.

## Verification / Validação

The exact release fixture has passed 17 local tests, two real Linux draft renders and full decode checks. The screenshot above is from those outputs, not a mockup. See [validation](validation.md) for measurements and limits (including Windows and live Claude Code session not exercised). CI is a local-script test, not end-to-end rendering. See [third-party licenses](../THIRD_PARTY.md); the repository is MIT but dependencies have their own terms.
