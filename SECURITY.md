# Security / Segurança

[English](#english) · [Português](#pt-br)

## English

### Report a vulnerability

**Do not open a public issue containing security details.** Use GitHub private reporting from the [Security tab](https://github.com/rickjs2005/milweb-video-studio/security) if the reporting button is available. If not, open a public issue only to ask for a private reporting channel, without describing the vulnerability, impact, exploit, credentials or personal information.

In the private channel, include affected release/commit, affected file/component, sanitized reproduction steps and likely impact. Do not send third-party data or secrets. Report issues reproducible in the current release or `main`; older versions may not receive updates. Maintainer availability and fixes are not guaranteed.

### Safe local use

- Review the skill source, installed scope and third-party audit findings before approving. Prefer a project-local, least-privileged environment. Do not bypass installation warnings.
- The standalone demo does not need paid API keys, login cookies or social credentials. Optional external tools/providers have their own trust, installation and authorization requirements.
- Render trusted, reviewed local compositions and analyze media you are authorized to use. An agent can invoke shell tools under its granted permissions; neither a green CI nor an installer scan guarantees safe execution.
- Never commit or paste secrets, private references, customer assets, unredacted logs or machine-specific personal paths. Keep customer work outside any public clone. Local ignores help but do not replace reviewing `git status` and the staged diff.
- Rotate a real exposed credential through its provider; deleting a file from the latest commit does not remove older copies or undo exposure.

## PT-BR

### Como reportar uma vulnerabilidade

**Não abra issue pública com detalhes de segurança.** Use o canal privado do GitHub na [aba Security](https://github.com/rickjs2005/milweb-video-studio/security), se o botão de reporte estiver disponível. Caso contrário, abra issue pública apenas pedindo um canal privado, sem descrever vulnerabilidade, impacto, exploração, credenciais ou dados pessoais.

No canal privado, indique release/commit afetado, arquivo/componente, reprodução sanitizada e impacto provável. Não envie dados de terceiros nem segredos. Reporte problemas reproduzíveis na release atual ou na `main`; versões antigas podem não receber correções. Não há garantia de prazo ou disponibilidade do mantenedor.

### Uso local seguro

- Revise código da skill, escopo da instalação e alertas de auditorias externas antes de aprovar. Prefira projeto local isolado, com menor privilégio. Não contorne os alertas de instalação.
- O demo independente não precisa de chaves de APIs pagas, cookies ou credenciais de redes sociais. Ferramentas e provedores opcionais têm requisitos próprios de instalação, confiança e autorização.
- Renderize composições locais confiáveis e revisadas; analise somente mídias autorizadas. Um agente pode executar ferramentas de shell com as permissões concedidas; CI verde e scanner do instalador não garantem execução segura.
- Não versione nem cole segredos, referências privadas, material de cliente, logs não sanitizados ou caminhos pessoais. Trabalhos de clientes ficam fora de clones públicos. Os ignores locais ajudam, mas não substituem rever `git status` e o diff staged.
- Se uma credencial real foi exposta, revogue/rotacione no provedor. Remover o arquivo no commit mais recente não apaga cópias antigas nem desfaz a exposição.
