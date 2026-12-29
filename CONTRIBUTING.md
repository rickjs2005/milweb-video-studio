# Contributing / Contribuir

[English](#english) · [Português](#pt-br)

## English

MilWeb Video Studio is an independent project maintained by [@rickjs2005](https://github.com/rickjs2005). Contributions to agent behavior, local tooling, documentation and reproducibility are welcome.

### Before working

1. Search existing issues. For bugs or requests, use [issue templates](https://github.com/rickjs2005/milweb-video-studio/issues/new/choose). Security reports must follow [SECURITY.md](SECURITY.md).
2. Fork the repository and create a focused branch from `main`. Review agent instructions and external dependencies before executing anything; use a local test project where possible.
3. For local Python checks, install Python 3.10+ and FFmpeg/ffprobe on PATH. The included script tests need no AI provider or speech model:
   ```bash
   python -m unittest discover -s tests -v
   ```
4. For visual or render changes, reproduce the [first render](docs/quickstart.md) using Node 22+, npm and a local browser. Provide an inspected frame or short video made from synthetic or authorized material, and actual quality-check results. A green script CI check alone is not a render test.
5. For agent-instruction changes, supply a small anonymized prompt, expected behavior, observed behavior and context/exception. Clearly distinguish a plan, actual execution and untested possibilities.

### Pull requests

Describe what changed and why; list commands executed, result and limits. Keep changes focused, including translations when user-facing documentation changes. Review the diff before submitting. Do not publish private video, customer/project files, tokens, cookies, passwords, private paths, logs containing personal data, `.env` files or model weights. Keep local reference media outside the repository.

Treat contributors respectfully. Do not post harassment, personal information or unsafe links. Include credit and the appropriate licensing notice for any material you have permission to contribute.

## PT-BR

MilWeb Video Studio é um projeto independente mantido por [@rickjs2005](https://github.com/rickjs2005). São bem-vindas contribuições ao comportamento dos agentes, ferramentas locais, documentação e reprodução dos resultados.

### Antes de começar

1. Pesquise issues existentes. Para bugs ou pedidos, use os [modelos de issue](https://github.com/rickjs2005/milweb-video-studio/issues/new/choose). Problemas de segurança seguem [SECURITY.md](SECURITY.md).
2. Faça um fork e crie uma branch focada a partir da `main`. Revise instruções e dependências externas antes de executá-las; use um projeto local de teste sempre que possível.
3. Para os checks Python locais, instale Python 3.10+ e FFmpeg/ffprobe no PATH. Os testes dos scripts não exigem provedor de IA ou modelo de fala:
   ```bash
   python -m unittest discover -s tests -v
   ```
4. Para mudanças visuais/render, reproduza o [primeiro render](docs/quickstart.md#pt-br) com Node 22+, npm e navegador local. Envie quadro inspecionado ou vídeo curto com material sintético/autorizado e resultados técnicos observados. CI verde de scripts não comprova render.
5. Para mudanças nas instruções, apresente prompt pequeno anonimizado, esperado, observado e contexto/exceção. Distinga plano, execução real e possibilidades ainda não testadas.

### Pull requests

Diga o que mudou e por quê; indique comandos executados, resultados e limites. Mantenha mudanças focadas, incluindo as traduções quando alterar documentação de uso. Revise o diff antes de abrir o PR. Não publique vídeos privados, dados de clientes, arquivos de projetos, tokens, cookies, senhas, caminhos particulares, logs com dados pessoais, arquivos `.env` ou pesos de modelos. Mantenha materiais locais de referência fora do repositório.

Trate os participantes com respeito. Não publique assédio, dados pessoais ou links inseguros. Credite e preserve as licenças apropriadas do que tiver autorização para contribuir.
