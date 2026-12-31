# Dependency-escape 🔓

[English](README.md) · [Português](README.pt-BR.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [简体中文](README.zh-CN.md)

Skill para IAs investigarem as dependências de um projeto — biblioteca, framework, serviço pago, imagem Docker, action de CI — e proporem alternativas **gratuitas, open source ou menos restritivas**, com compatibilidade, esforço de troca e risco avaliados antes de qualquer mudança.

Todo projeto acumula dependência que cobra: assinatura que estourou o plano grátis, licença que mudou e virou armadilha, biblioteca abandonada há 3 anos, pacote gigante pra usar uma função. Essa skill acha essas dependências, classifica cada uma e entrega um plano de troca ordenado — do "apaga, o nativo já faz" até a migração grande, uma de cada vez.

## Como usar

Instale a skill na sua IA (Claude, Muse, Copilot, Cursor...) e mande o gatilho com o link do repositório ou a pasta do projeto:

```
/deps https://github.com/usuario/projeto
/deps ./meu-projeto
```

Só isso. A IA inventaria as dependências (package.json, requirements, Cargo, go.mod, Dockerfile, workflows...), classifica cada uma — 💸 paga, 🔒 restritiva, 💀 abandonada, 🐘 pesada, ⚠️ arriscada ou ✅ saudável —, investiga alternativas verificadas e entrega o relatório com nota por dependência e plano de troca.

Também funciona sem gatilho: "analisa as dependências desse projeto" ou "tem alternativa grátis pra isso?" acionam a skill do mesmo jeito.

## O que a skill ensina

- **Inventário completo** — 13 ecossistemas (JS, Python, Rust, Go, Java, PHP, Ruby, .NET, Flutter, Elixir, Docker, CI), dependência direta e transitiva, declarada e não usada, e serviço externo pago que não aparece no arquivo de dependências.
- **Classificação com critério** — paga, restritiva, abandonada, pesada, arriscada ou saudável, com licença explicada em linguagem prática: permissiva, copyleft fraco, copyleft forte, source-available (que não é open source de verdade) e sem licença.
- **Alternativa só verificada** — existe, está viva, licença lida no arquivo, cobre o uso real do projeto. Sem verificação, não propõe. Sem alternativa boa, diz que não tem.
- **Compatibilidade antes do entusiasmo** — API, versão/runtime, licença, esforço de troca de XS a XL, risco do que pode quebrar em silêncio e como testar.
- **Nota por dependência** — 0 a 10 com desconto justificado, e as três piores destacadas pra média não esconder o problema.
- **Plano de troca ordenado** — cada passo é um PR separado e testável. Nunca "troca tudo de uma vez".

## Limite honesto

A skill **propõe, não troca sozinha**: alternativa não é troca automática, e toda troca exige teste no projeto antes de produção. Nota e esforço são estimativas fundamentadas no código — ela lê arquivos, não roda o projeto nem mede performance. Alternativa gratuita pode custar tempo de manutenção que o plano pago incluía; o relatório mostra ganho e custo escondido, e quem decide é o dono do projeto. Preço, licença e atividade são conferidos na fonte, na data da análise — e mudam, então confira de novo antes de executar o plano.

## Arquivos

- `SKILL.md` — a skill completa: gatilho `/deps`, inventário, classificação, investigação de alternativas, compatibilidade, nota e formato do relatório.
- `exemplo-relatorio.md` — relatório de exemplo num projeto fictício, mostrando o formato de entrega.

## Licença

MIT — use, copie e melhore à vontade.

Feito por [Miguel Pires](https://github.com/miguelpiresmatiassilva) · TexWeb
