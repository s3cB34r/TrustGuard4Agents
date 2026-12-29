# TrustGuard for Agents

[![Licença: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Versão](https://img.shields.io/badge/version-0.1-blue.svg)
![UNKNOWN? → fail closed](https://img.shields.io/badge/UNKNOWN%3F_%E2%86%92_fail_closed-red)

**Bem-vindo!** Se o seu agente de IA instala ferramentas, pacotes ou
modelos em seu nome, o TrustGuard oferece uma forma simples e
auditável de decidir o que entra — e o que fica de fora. Comece pelo
[guia rápido](#quickstart) abaixo, leia as regras completas em
[`SPEC.md`](SPEC.md) e adapte o procedimento à sua própria
configuração. O TrustGuard é gratuito e de código aberto sob a
[licença MIT](LICENSE).

Um procedimento de portão de segurança fail-closed para
configurações de agentes de IA que instalam ferramentas, pacotes e
modelos de terceiros.

**Idiomas:** [English](README.md) | [Deutsch](README.de.md) | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | **Português** | [Français](README.fr.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

## O problema

Os agentes de IA instalam cada vez mais software em nome dos seus
operadores: ferramentas de repositórios, pacotes de registos, pesos
de modelos de hubs — muitas vezes com pouco mais do que uma vista de
olhos rápida a um README. Uma única execução de um scanner não é um
procedimento de aprovação, e «sem resultados» não é o mesmo que
«verificado e seguro».

## A ideia

O TrustGuard é um **procedimento**, não um framework nem uma peça de
software. Cada artefacto externo — uma ferramenta, um repositório,
um pacote, um modelo local — passa por um conjunto fixo de etapas
**antes** de ser instalado ou executado. Cada etapa produz um de
quatro vereditos:

| Veredito | Significado |
|---|---|
| **PASS** | Todas as etapas obrigatórias foram executadas, sem resultados críticos em aberto, evidência documentada. |
| **WARN** | Resultados ou lacunas com um risco limitado e explicitamente nomeado. Utilizar apenas com a aprovação explícita do proprietário. |
| **BLOCKED** | Sem licença, uma vulnerabilidade crítica alcançável, exfiltração de dados inexplicada, uma verificação de risco de execução falhada — ou o proprietário diz que não. |
| **UNKNOWN** | Uma etapa não foi executada, faltava uma ferramenta, ou a fonte não pôde ser verificada. |

Três regras mantêm tudo unido:

1. **UNKNOWN é fail-closed.** Nunca se torna silenciosamente PASS.
2. **O pior estado relevante de uma única etapa decide o veredito
   global.** Um bom resultado numa etapa nunca apaga um BLOCKED ou
   um UNKNOWN noutra.
3. **WARN requer uma decisão humana.** Só o proprietário pode
   aprovar um WARN — e uma aprovação nunca levanta um BLOCKED nem
   um UNKNOWN.

Cada execução do portão é **registada**: o que foi verificado, qual
a versão e o hash, quando, os resultados por etapa, o veredito
global e quem verificou.

O TrustGuard não substitui os scanners. Orquestra os scanners de
código aberto existentes e a aprovação humana num único procedimento
de decisão auditável.

## Conteúdo do repositório

- **`SPEC.md`** — a especificação completa do portão: etapas 0–8,
  lógica de vereditos, regras de decisão, requisitos de registo,
  escalonamento.
- **`templates/adoption-prompt.md`** — um modelo de prompt para
  copiar e colar que permite a um segundo agente (ou a um agente
  revisor) adotar o mesmo portão no seu próprio ambiente.
- **`templates/gate-log-template.md`** — um modelo de registo vazio
  para registar as execuções do portão.
- **`examples/synthetic-run.md`** — um exemplo de execução do portão
  totalmente fictício, para que possa ver o formato antes da sua
  primeira execução real.
- **`LICENSE`** — MIT.

## Quickstart

1. **Leia `SPEC.md`** e decida que etapas são obrigatórias para
   cada classe de artefacto no seu ambiente (ferramenta, pacote,
   modelo).
2. **Faça um inventário** do seu ambiente: sistema operativo,
   runtimes, scanners já disponíveis, software já instalado. Tudo o
   que não conseguir verificar começa como UNKNOWN.
3. **Crie um registo do portão** usando
   `templates/gate-log-template.md`, no registo que a sua
   configuração utilizar.
4. **Verifique a sua configuração de scanner** num exemplo
   sintético deliberadamente vulnerável antes de confiar nela com
   candidatos reais.
5. **Execute o portão sobre tudo o que é novo**, sem exceção —
   incluindo qualquer scanner que queira instalar para executar o
   próprio portão.

Para espalhar o portão para outro agente na sua configuração,
entregue-lhe `templates/adoption-prompt.md` com os marcadores
preenchidos.

## Adaptação

O procedimento é deliberadamente independente do ambiente. Cada
configuração deve definir por si mesma: as etapas obrigatórias por
classe de artefacto, onde reside o registo do portão e como o
proprietário concede (ou recusa) uma aprovação WARN. Essas decisões
pertencem às suas próprias notas de operação, não a esta
especificação.

## Licença

MIT — ver [LICENSE](LICENSE).
