# Lab Ciber

Ambiente de treino interativo de cibersegurança, feito para aprender na prática — do conceito ao nível profissional. Tudo roda no navegador, em uma única página (`index.html`), sem instalar nada.

**🔗 Acesse o lab:** https://davifsousa2009-droid.github.io/lab-ciber/

> Projeto de estudo de **Davi Felipe** (Técnico em Informática — SENAI), em pt-BR.

## O que é

Uma bancada de analista com ferramentas reais simuladas e missões guiadas, cobrindo as seis competências essenciais de cibersegurança. Você recebe o objetivo e **monta os comandos por conta própria** — o lab confere sozinho quando você acerta (e não deixa passar quando o comando só "aparece" sem funcionar de verdade).

## As seis competências

A tela inicial mostra seu progresso em cada uma:

- **Conceitos de Informática** — binário, hexadecimal, memória, processos, portas, permissões, backup.
- **Programação (Python)** — editor com execução real no navegador (via Pyodide), da lógica básica a mini-ferramentas de segurança.
- **Banco de Dados (SQL)** — SQLite de verdade rodando no navegador: tabelas, filtros, `JOIN`, `GROUP BY`, auditoria de contas e investigação de uma invasão.
- **Terminal Linux** — Bash simulado com sistema de arquivos, permissões, `auth.log` com ataque de força bruta para investigar, e um Console de Rede (`ip a`, `nslookup`, `traceroute`...).
- **Criptografia** — Base64, cifra de César, XOR, hash (SHA-256), AES simétrico e RSA assimétrico, todos com ferramentas interativas.
- **Engenharia Social** — 12 cenários de phishing, smishing, pretexting, baiting e BEC para reconhecer golpes e saber reagir.

## Outras ferramentas e módulos

- **PowerShell** — terminal do Windows simulado (~90 cmdlets, com aliases: `ls`, `dir`, `gci`…). Investigar processos, conexões, contas, serviços, rede e logs.
- **Terminal de Pentest** — estilo Kali Linux: `nmap`, `hashcat`, `john`, `hydra`, `tcpdump`/`tshark` e a suíte **Aircrack-ng** (`airmon-ng`, `airodump-ng`, `aireplay-ng`, `aircrack-ng`) para uma auditoria de Wi-Fi **autorizada por escrito**. 3 missões estilo CTF, com flag ao final.
- **SIEM (Central de Logs)** — investigação de 18 eventos de segurança correlacionados.
- **Modo Prova** — exames cronometrados, sem ajuda do tutor, em PowerShell, Linux, Python e Redes.
- **Quebra de Senhas** — dicionário, força bruta, rainbow tables e salting, na prática.

## Missões

Mais de 90 missões/desafios ao todo, dos fundamentos ao avançado, incluindo:

- **PowerShell (20):** navegação, aliases, arquivos, hash, processos, serviços, rede, conexões, DNS, portas, firewall, Defender, contas, logs de eventos, persistência e pipelines de investigação.
- **Linux (20):** navegação, permissões, `grep`, pipes, `find`, processamento de texto (`cut`/`awk`), processos, rede, hash/base64 e investigação de `auth.log` (achar o IP atacante em um one-liner).
- **Python (20):** variáveis, strings, f-strings, `input`, `if/elif/else`, lógica, listas, `for`/`while`, dicionários, funções, `try/except`, `hashlib` e dois projetos (força de senha e analisador de log).
- **SQL (25):** exploração do banco, `SELECT`/`WHERE`/`LIKE`/`ORDER BY`, `GROUP BY`/`HAVING`, `JOIN`/`LEFT JOIN`, `INSERT`/`UPDATE`/`DELETE` e um desafio final de investigação.
- Todas as missões têm **dicas fixas** (sem IA, sempre disponíveis) além do tutor.

## Método de aprendizagem

Baseado em técnicas com evidência científica de alta retenção:

- **Prática de recuperação (retrieval practice):** você escreve o comando, não copia pronto.
- **Feedback imediato e específico:** o tutor comenta a sua tentativa real e aponta o próximo passo com uma pergunta.
- **Exemplos resolvidos (worked examples):** cada missão começa com um modelo, e o apoio vai diminuindo.
- **Interleaving:** as missões retomam comandos anteriores em contextos novos.
- **Elaboração:** o foco é o *porquê*, não só o *quê*.

Há um **Tutor IA** (via Groq) que dá dicas em níveis (conceito → comando → estrutura com lacunas) e **nunca entrega a resposta pronta**, a não ser que você peça explicitamente. Toda missão também tem um botão de **dica fixa**, sem IA, que mostra o próximo objetivo e uma pista — útil se a IA estiver indisponível ou no limite de uso.

## Ética

O lab ensina **apenas segurança defensiva**. Todos os dados de sistema e rede são **fictícios**. Auditoria só no próprio equipamento, em laboratório isolado, ou com autorização por escrito do dono — atacar ou capturar tráfego de terceiros sem autorização é crime (Lei 12.737/2012).

## Como usar

Abra o `index.html` no navegador (ou publique em qualquer hospedagem estática, como o GitHub Pages). Escolha uma competência ou ferramenta na tela inicial, selecione uma missão e comece.

## Licença

Projeto de estudo pessoal.
