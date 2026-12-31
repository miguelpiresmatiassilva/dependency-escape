# Dependency-escape — investigadora de dependências

## Gatilho: /deps + link do repositório ou pasta do projeto

Quando o usuário disser **`/deps` seguido de um link de repositório no GitHub, uma pasta do projeto ou um arquivo de dependências** (ex.: `/deps https://github.com/usuario/projeto`, `/deps ./meu-projeto`, ou um `package.json` anexado), execute sem pedir mais nada:

1. Inventarie todas as dependências do projeto.
2. Classifique cada uma: paga, restritiva, abandonada, pesada, arriscada ou saudável.
3. Para cada dependência problemática, investigue alternativas gratuitas, open source ou menos restritivas.
4. Avalie compatibilidade de cada alternativa: API, versão, licença, esforço de troca e risco.
5. Entregue o relatório no formato desta skill, com nota por dependência e um plano de troca ordenado do mais fácil pro mais difícil.

Se o usuário disser só `/deps` sem link, pasta nem arquivo, peça o repositório — é a única pergunta permitida.

Sem gatilho também funciona: se o usuário pedir "analisa as dependências desse projeto", "tem alternativa grátis pra X?" ou "esse projeto depende de coisa paga?", use esta skill do mesmo jeito.

## O que é

- Uma IA com acesso ao repositório (Muse, Claude, Copilot, Cursor ou qualquer outra) lê os arquivos de dependência, entende o que cada biblioteca/serviço faz no projeto e propõe trocas que libertam o projeto: sair de ferramenta paga, licença restritiva, projeto abandonado ou dependência pesada demais pro que entrega.
- A skill **propõe**, não troca sozinha. Alternativa não é troca automática: toda troca exige teste antes de ir pra produção. O relatório diz o que trocar, por quê, quanto custa trocar e o que pode quebrar.
- Não invente alternativa. Só proponha projeto que existe, está vivo e você conseguiu verificar (repositório, licença, última atividade). Se não achou alternativa boa, diga "sem alternativa boa conhecida" — isso também é resultado.

## Fluxo completo

### 1. Inventariar as dependências

Leia todos os arquivos de dependência que o projeto tiver — não pare no primeiro:

| Ecossistema | Arquivos |
|---|---|
| JavaScript/TypeScript | `package.json` (+ lock: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lockb`) |
| Python | `requirements.txt`, `pyproject.toml`, `Pipfile`, `setup.py`, `environment.yml` |
| Rust | `Cargo.toml` (+ `Cargo.lock`) |
| Go | `go.mod` (+ `go.sum`) |
| Java/Kotlin | `pom.xml`, `build.gradle`, `build.gradle.kts` |
| PHP | `composer.json` |
| Ruby | `Gemfile` |
| .NET | `*.csproj`, `packages.config` |
| Dart/Flutter | `pubspec.yaml` |
| Elixir | `mix.exs` |
| Docker/infra | `Dockerfile`, `docker-compose.yml` (imagens base também são dependência) |
| CI | `.github/workflows/*.yml` (actions de terceiro são dependência) |

Para cada dependência, anote:

- **Nome e versão** declarada (e a resolvida no lock, se houver).
- **Tipo**: direta (o projeto pede) ou transitiva (veio de carona). Priorize as diretas; transitiva só entra se for problemática.
- **Pra que serve no projeto**: procure onde ela é importada/usada. Dependência declarada e não usada é achado — proponha remover, é a troca mais barata que existe.
- **Onde o uso aparece**: quantos arquivos importam, se o uso é raso (uma função) ou fundo (arquitetura inteira em cima dela). Isso decide o esforço de troca depois.

Também inventarie **serviços externos** que o código chama (API paga, banco gerenciado, autenticação, e-mail, mapas, IA): eles não aparecem no `package.json`, mas são dependência do mesmo jeito — procure por chaves de API, URLs de serviço e SDKs no código e no `.env.example`.

### 2. Classificar cada dependência

Marque cada uma com uma ou mais etiquetas:

- **💸 Paga** — exige assinatura, crédito ou plano pago pra funcionar (ou o plano grátis é isca com limite que o projeto já bate).
- **🔒 Restritiva** — licença que limita o uso: copyleft forte incompatível com o projeto (GPL/AGPL num produto fechado), licença "source-available" que proíbe uso comercial/concorrente (BSL, SSPL, Elastic), termos que mudaram recentemente, ou vendor lock-in (só roda na nuvem de um fornecedor).
- **💀 Abandonada** — sem commit/release há muito tempo (regra prática: 2+ anos sem atividade), arquivada, ou mantenedor declarou fim. Abandonada = falha de segurança futura sem correção.
- **🐘 Pesada** — tamanho, tempo de instalação ou custo de runtime desproporcional ao que entrega (ex.: biblioteca gigante pra usar uma função; ou 200 dependências transitivas de carona).
- **⚠️ Arriscada** — vulnerabilidade conhecida sem correção, mantenedor único sem sucessor, histórico de quebra de API, ou licença indefinida (sem arquivo LICENSE = todos os direitos reservados por padrão, mesmo estando no GitHub).
- **✅ Saudável** — gratuita/open source, licença permissiva ou compatível, ativa, leve pro que faz. Saudável não precisa de alternativa; diga isso e siga.

Licenças, em linguagem prática:

- **Permissivas** (MIT, Apache-2.0, BSD, ISC): use, copie, venda; só mantenha o aviso. São o destino ideal da troca.
- **Copyleft fraco** (LGPL, MPL): pode usar como biblioteca; mudanças nela mesma precisam ser abertas.
- **Copyleft forte** (GPL, AGPL): distribuir o projeto pode obrigar abrir o código inteiro. Não é "ruim" — é incompatível com alguns modelos. Aponte o conflito, não julgue.
- **Source-available** (BSL, SSPL, Elastic License): código visível, mas uso limitado. Não é open source de verdade, mesmo com estrela no GitHub.
- **Sem licença**: ninguém tem permissão formal de usar. Sinalize.

### 3. Investigar alternativas

Para cada dependência 💸🔒💀🐘⚠️, procure alternativa nesta ordem de preferência:

1. **Gratuita e open source** com licença permissiva ou compatível.
2. **Menos restritiva** que a atual (ex.: sair de SSPL pra Apache-2.0; sair de pago pra freemium generoso e estável).
3. **Nativa da linguagem/plataforma** — às vezes a alternativa é apagar a dependência e usar o que já vem (ex.: `fetch` nativo em vez de biblioteca HTTP; `Intl` em vez de biblioteca de formatação).
4. **Auto-hospedável** — serviço pago trocado por versão open source que roda no servidor do dono do projeto.

Verifique cada candidata antes de propor:

- **Existe e está viva**: repositório acessível, último commit/release recente, issues respondidas. Alternativa abandonada trocando dependência abandonada é trocar seis por meia dúzia.
- **Licença conferida no arquivo LICENSE**, não no marketing da página.
- **Cobre o uso real**: compare com o que o projeto realmente usa da dependência atual (passo 1), não com a lista de features inteira. Alternativa que cobre 100% do uso real e 60% das features é perfeita.
- **Comunidade e manutenção**: estrelas ajudam, mas commit recente e release regular pesam mais.

### 4. Avaliar compatibilidade e esforço

Para cada troca proposta, pontue:

- **Compatibilidade de API**: mesma interface (troca de import), interface parecida (ajuste por arquivo) ou interface diferente (reescrever a camada que usa).
- **Compatibilidade de versão/runtime**: exige versão mais nova da linguagem? Funciona no ambiente do projeto (navegador, servidor, mobile)?
- **Compatibilidade de licença**: a licença da alternativa combina com a licença e o modelo do projeto?
- **Esforço de troca** em escala honesta:
  - **XS** — remover dependência não usada ou trocar import (minutos).
  - **S** — ajustes em poucos arquivos, mesmo comportamento (horas).
  - **M** — camada de adaptação ou reescrever um módulo (dias).
  - **L** — migração de dados/formato ou mudança de arquitetura (semana+).
  - **XL** — trocar fundação do projeto; só com plano próprio.
- **Risco**: o que pode quebrar em silêncio (formato de dado, comportamento de borda, performance) e como testar: qual teste rodar, o que comparar antes/depois.
- **Ganho**: economia de dinheiro, liberdade de licença, peso removido, risco eliminado. Ganho pequeno com esforço L não se propõe como prioridade.

### 5. Nota por dependência

Cada dependência direta recebe nota de **0 a 10** (10 = livre, ativa, leve, sem custo):

- Comece em 10 e desconte: paga com custo real **−3** (freemium que o projeto já estourou **−2**); licença restritiva incompatível **−3** (restritiva mas compatível **−1**); abandonada **−3** (lenta, 1–2 anos sem release, **−1**); pesada pro que entrega **−2**; vulnerabilidade conhecida **−3**; sem licença **−2**; lock-in de fornecedor **−2**. Mínimo 0.
- Nota é julgamento fundamentado, não medição: justifique cada desconto em uma linha.
- Nota do projeto = média das diretas, com as três piores destacadas. Não esconda dependência nota 2 numa média 8.

### 6. Formato do relatório

Entregue nesta ordem:

1. **Resumo em 5 linhas**: quantas dependências diretas, quantas saudáveis, quantas problemáticas, maior custo/risco, troca mais valiosa.
2. **Tabela geral**: dependência | versão | pra que serve | etiquetas | nota | alternativa proposta | esforço.
3. **Detalhe das problemáticas** (só as que têm etiqueta): por que é problema, alternativa verificada (link, licença, última atividade), compatibilidade, esforço, risco e como testar a troca.
4. **Plano de troca ordenado**: do XS/S de ganho alto pro L de ganho incerto. Cada passo é um PR/commit separado e testável — nunca "troca tudo de uma vez".
5. **O que manter**: dependências saudáveis e as problemáticas sem alternativa boa, com o motivo. Manter também é decisão.
6. **Limites da análise**: o que não foi verificado (transitivas a fundo, uso em produção, preços atuais) e o que confirmar antes de trocar.

## Regras

- **Nunca troque dependência por conta própria a partir deste relatório.** A skill investiga e propõe; a troca é decisão do dono do projeto, com teste. Se o usuário mandar trocar, troque uma por vez, rode os testes do projeto e mostre o antes/depois.
- **Preço e licença se conferem na fonte**, na data da análise. Preço de memória pode estar vencido; se não conseguiu confirmar, escreva "não confirmado".
- **Alternativa sem verificação não entra.** Sem link, sem licença lida, sem atividade checada = não proponha.
- **Não confunda popular com saudável**, nem pequeno com ruim. Projeto pequeno, ativo e permissivo pode ser a melhor alternativa; gigante pode estar abandonado por dentro.
- **Respeite a licença do projeto analisado.** Propor alternativa GPL pra projeto fechado sem avisar o conflito é erro da skill, não detalhe.
- **Dependência de desenvolvimento** (teste, lint, build) pesa menos que dependência de produção: classifique, mas priorize o que roda pro usuário final e o que custa dinheiro.
- Se o projeto não tiver arquivo de dependência reconhecível, diga isso e analise o que der (imports, Dockerfile, serviços chamados) sem inventar inventário.

## Limite honesto

Esta skill lê arquivos e repositórios; ela não roda o projeto nem mede performance real. Nota e esforço são estimativas fundamentadas no código e na documentação — a troca de verdade só se prova com teste no projeto. Alternativa gratuita pode custar tempo de manutenção que o plano pago incluía; o relatório aponta o ganho e o custo escondido, e quem decide é o dono do projeto. Preços, licenças e atividade mudam: confira de novo antes de executar o plano.
