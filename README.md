# Lab Ciber

Ambiente de treino interativo de cibersegurança, feito para aprender na prática — do conceito ao nível profissional. Tudo roda no navegador, em uma única página (`index.html`), sem instalar nada.

**🔗 Acesse o lab:** https://davifsousa2009-droid.github.io/lab-ciber/

> Projeto de estudo de **Davi Felipe** (Técnico em Informática — SENAI), em pt-BR.

## O que é

Uma bancada de analista com três ferramentas reais simuladas e missões guiadas. Você recebe o objetivo e **monta os comandos por conta própria** — o lab confere sozinho quando você acerta.

## Ferramentas

- **PowerShell** — terminal do Windows simulado (~90 cmdlets, com aliases: `ls`, `dir`, `gci`…). Investigar processos, conexões, contas, serviços, rede e logs.
- **Python** — editor com execução real no navegador (via Pyodide). Da lógica básica a mini-ferramentas de segurança.
- **Terminal Linux** — Bash simulado com sistema de arquivos e um `auth.log` com um ataque de força bruta para investigar.

## Missões

**60 missões** no total — 20 em cada trilha, dos fundamentos ao avançado:

- **PowerShell (20):** navegação, aliases, arquivos, hash, processos, serviços, rede, conexões, DNS, portas, firewall, Defender, contas, logs de eventos, persistência e pipelines de investigação.
- **Linux (20):** navegação, permissões, `grep`, pipes, `find`, processamento de texto (`cut`/`awk`), processos, rede, hash/base64 e investigação de `auth.log` (achar o IP atacante em um one-liner).
- **Python (20):** variáveis, strings, f-strings, `input`, `if/elif/else`, lógica, listas, `for`/`while`, dicionários, funções, `try/except`, `hashlib` e dois projetos (força de senha e analisador de log).

## Método de aprendizagem

Baseado em técnicas com evidência científica de alta retenção:

- **Prática de recuperação (retrieval practice):** você escreve o comando, não copia pronto.
- **Feedback imediato e específico:** o tutor comenta a sua tentativa real e aponta o próximo passo com uma pergunta.
- **Exemplos resolvidos (worked examples):** cada missão começa com um modelo, e o apoio vai diminuindo.
- **Interleaving:** as missões retomam comandos anteriores em contextos novos.
- **Elaboração:** o foco é o *porquê*, não só o *quê*.

Há um **Tutor IA** que dá dicas em níveis (conceito → comando → estrutura com lacunas) e **nunca entrega a resposta pronta**, a não ser que você peça explicitamente.

## Ética

O lab ensina **apenas segurança defensiva**. Todos os dados de sistema e rede são **fictícios**. Auditoria só no próprio equipamento ou em laboratório isolado — atacar sistemas de terceiros sem autorização é crime (Lei 12.737/2012).

## Como usar

Abra o `index.html` no navegador (ou publique em qualquer hospedagem estática, como o GitHub Pages). Escolha uma ferramenta na tela inicial, selecione uma missão e comece.

## Licença

Projeto de estudo pessoal.
