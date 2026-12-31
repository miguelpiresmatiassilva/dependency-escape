# Exemplo de relatório — /deps num projeto fictício

> Projeto de exemplo: um site de agendamento em JavaScript. Nomes de bibliotecas reais, situação inventada pra mostrar o formato. Preços e atividade são ilustrativos — num relatório de verdade, tudo é conferido na fonte, na data da análise.

## Resumo

14 dependências diretas: 9 saudáveis, 5 problemáticas. Maior custo: o serviço de e-mail pago, que o projeto já estourou no plano grátis. Maior risco: a biblioteca de datas abandonada há 3 anos. Troca mais valiosa: remover a biblioteca HTTP — o `fetch` nativo cobre todo o uso, esforço XS.

**Nota do projeto: 7,1/10** — piores: `moment` (4), serviço de e-mail pago (5), `request` (5).

## Tabela geral

| Dependência | Versão | Pra que serve | Etiquetas | Nota | Alternativa | Esforço |
|---|---|---|---|---|---|---|
| react | 19.x | interface | ✅ | 10 | manter | — |
| moment | 2.30 | formatar datas | 💀 🐘 | 4 | `Intl.DateTimeFormat` nativo ou date-fns | S |
| request | 2.88 | chamadas HTTP | 💀 | 5 | `fetch` nativo | XS |
| serviço de e-mail (SDK) | 7.x | e-mail de confirmação | 💸 🔒 | 5 | versão open source auto-hospedável | M |
| biblioteca de gráficos paga | 4.x | dashboard | 💸 | 6 | alternativa open source MIT | M |
| lodash | 4.17 | utilidades | 🐘 | 7 | importar só as funções usadas | XS |
| …demais 8 | — | — | ✅ | 9–10 | manter | — |

## Detalhe das problemáticas

### moment 2.30 — nota 4 (💀 abandonada, 🐘 pesada)

- **Problema**: projeto em modo manutenção declarado pelos autores; pacote grande com todos os idiomas embutidos, e o projeto usa só formatação pt-BR em 6 arquivos.
- **Alternativa verificada**: `Intl.DateTimeFormat` nativo do navegador/Node — zero dependência, cobre formatação de data/hora em pt-BR. Se precisar de cálculo de datas, date-fns (MIT, ativo) importa função por função.
- **Compatibilidade**: API diferente, mas uso raso (6 arquivos, 3 formatos). Esforço **S**.
- **Risco**: formato de saída levemente diferente. Testar comparando as telas de agendamento antes/depois.

### request 2.88 — nota 5 (💀 abandonada)

- **Problema**: depreciada oficialmente desde 2020; o projeto usa em 2 arquivos pra GET/POST simples.
- **Alternativa verificada**: `fetch` nativo. Esforço **XS** — trocar import e ajustar tratamento de erro.
- **Risco**: `fetch` não rejeita em erro HTTP; conferir os dois pontos de chamada.

### Serviço de e-mail pago — nota 5 (💸 pago, 🔒 lock-in)

- **Problema**: plano grátis estourado; templates presos no painel do fornecedor.
- **Alternativa verificada**: servidor de e-mail open source auto-hospedável (licença permissiva, ativo) — custo vira o servidor que o projeto já tem.
- **Compatibilidade**: SDK diferente, templates precisam migrar. Esforço **M**.
- **Risco**: entregabilidade (SPF/DKIM) é trabalho do dono agora. Testar envio pra Gmail/Outlook antes de desligar o pago. Ganho real, custo escondido real — decisão do dono.

## Plano de troca ordenado

1. **XS** — remover `request`, usar `fetch` nativo. Um PR, testes de integração das 2 chamadas.
2. **XS** — importar só as funções usadas do lodash (ou apagar, se forem 2–3).
3. **S** — trocar `moment` por `Intl.DateTimeFormat`; comparar telas.
4. **M** — migrar gráficos pra alternativa MIT; conferir os 4 gráficos do dashboard.
5. **M** — e-mail auto-hospedável, por último e só se o dono aceitar cuidar de entregabilidade.

## O que manter

React e as outras 8 saudáveis: gratuitas, permissivas, ativas. Trocar por trocar não liberta ninguém.

## Limites da análise

Transitivas não foram auditadas uma a uma; preços conferidos na página pública na data do relatório; performance não foi medida rodando o projeto. Confirmar preço e licença de novo antes de executar cada passo do plano.
