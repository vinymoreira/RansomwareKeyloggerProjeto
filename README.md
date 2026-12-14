# Simulação de Malwares em Python: Ransomware e Keylogger (Ambiente Seguro)

> **Aviso Legal e Ético:** Todos os códigos e testes documentados neste repositório foram executados exclusivamente em **ambiente controlado de laboratório** (máquina virtual Kali Linux e ambiente Windows local de testes), utilizando arquivos fictícios e contas de teste, com finalidade estritamente educacional e de conscientização em Segurança da Informação.

Este projeto documenta a implementação prática, os testes realizados e a análise defensiva do desafio de simulação de malwares em Python, utilizando como base os códigos disponibilizados pela **professora Isadora Ferrão**, com capturas de tela e evidências produzidas durante a execução em laboratório.

---

## Sumário

1. [Estrutura do Repositório](#estrutura-do-repositório)
2. [Ransomware Simulado](#ransomware-simulado)
   - [Arquivos de Teste e Funcionamento](#arquivos-de-teste-e-funcionamento)
   - [Criptografia (`ransoware.py`) e Mensagem de Resgate](#criptografia-ransowarepy-e-mensagem-de-resgate)
   - [Descriptografia (`descriptografar.py`)](#descriptografia-descriptografarpy)
   - [Evidências dos Testes](#evidências-dos-testes)
3. [Keylogger Simulado](#keylogger-simulado)
   - [Captura de Teclas e Furtividade (`keylogger.pyw`)](#captura-de-teclas-e-furtividade-keyloggerpyw)
   - [Envio Automático por E-mail (`keylogger_email.py`)](#envio-automático-por-e-mail-keylogger_emailpy)
   - [Evidências dos Testes](#evidências-dos-testes-1)
4. [Reflexão sobre Defesa e Medidas de Prevenção](#reflexão-sobre-defesa-e-medidas-de-prevenção)

---

## Estrutura do Repositório

```text
.
├── CodigosProfessoraIsadoraFerrao/
│   ├── Keylogger/
│   │   ├── log.txt
│   │   └── Keylogger/
│   │       ├── keylogger.pyw
│   │       ├── keylogger_email.py
│   │       └── log.txt
│   └── MALWARE/
│       └── MALWARE/
│           ├── chave.key
│           ├── descriptografar.py
│           ├── LEIA ISSO.txt
│           ├── ransoware.py
│           └── test_files/
│               ├── dados_confidenciais
│               └── senhas.txt
├── Imagens/
│   ├── KeylogTeste/
│   │   ├── 1.png
│   │   └── 2.png
│   └── RansomwareTeste/
│       ├── ArquivoDadosConfidenciaisDepoispng.png
│       ├── ArquivoSenhasAntes.png
│       ├── ArquivoSenhasDepois.png
│       ├── execucaoCodigoRansowarePython.png
│       └── logTextoAntes.png
└── README.md
```

---

## Ransomware Simulado

### Arquivos de Teste e Funcionamento

Para simular um ataque sem comprometer dados reais, foram utilizados arquivos fictícios dentro do diretório [`test_files`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files):

- [`dados_confidenciais`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/dados_confidenciais): armazena nome, usuário, perfil e senha fictícios em texto claro.
- [`senhas.txt`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/senhas.txt): armazena uma credencial fictícia em texto claro (`senha1: DIO_2025@hackers!@#`).

### Criptografia (`ransoware.py`) e Mensagem de Resgate

O script [`ransoware.py`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/ransoware.py) utiliza criptografia simétrica **Fernet** (da biblioteca `cryptography`) e executa o seguinte fluxo:

1. **Geração e salvamento da chave (`gerar_chave` / `carregar_chave`):** gera uma chave Fernet e a salva em [`chave.key`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/chave.key).
2. **Varredura de alvos (`encontrar_arquivos`):** percorre recursivamente o diretório `test_files` com `os.walk`, ignorando o próprio script e arquivos `.key`.
3. **Criptografia (`criptografar_arquivo`):** lê os bytes originais de cada arquivo, cifra com `Fernet(chave).encrypt(dados)` e sobrescreve o arquivo original com o conteúdo cifrado.
4. **Nota de resgate (`criar_mensagem_resgate`):** cria o arquivo [`LEIA ISSO.txt`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/LEIA%20ISSO.txt) simulando a exigência de pagamento para liberação da chave:

```text
Seus arquivos foram criptografados!
Envia 1 bitcoin para o endereço X e envie o comprovante!
Depois disso, enviaremos a chave para você recuperar seus dados!
```

### Descriptografia (`descriptografar.py`)

O script [`descriptografar.py`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/descriptografar.py) realiza o processo inverso para restauração controlada dos dados no laboratório:

1. Carrega a chave armazenada em `chave.key`.
2. Localiza os arquivos em `test_files`.
3. Aplica `Fernet(chave).decrypt(dados)` e grava novamente o conteúdo original em cada arquivo, exibindo `"Arquivos restaurados com sucesso"`.

### Evidências dos Testes

1. **Estado original antes da criptografia** (`dados_confidenciais` em texto claro):

![Conteúdo original do arquivo dados_confidenciais antes da criptografia](./Imagens/RansomwareTeste/ArquivoSenhasAntes.png)

2. **Execução do script `ransoware.py` no terminal (Kali Linux):**

![Execução do script ransoware.py exibindo confirmação no terminal](./Imagens/RansomwareTeste/execucaoCodigoRansowarePython.png)

3. **Arquivos após a criptografia** (conteúdo substituído por tokens Fernet/Base64 iniciados por `gAAAAAB...`):

| `dados_confidenciais` criptografado | `senhas.txt` criptografado |
| :---: | :---: |
| ![dados_confidenciais criptografado](./Imagens/RansomwareTeste/ArquivoDadosConfidenciaisDepoispng.png) | ![senhas.txt criptografado](./Imagens/RansomwareTeste/ArquivoSenhasDepois.png) |

---

## Keylogger Simulado

### Captura de Teclas e Furtividade (`keylogger.pyw`)

O script [`keylogger.pyw`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/keylogger.pyw) usa `pynput.keyboard.Listener` para interceptar eventos de teclado e registrar o que é digitado em [`log.txt`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/log.txt):

- **Extensão `.pyw` (furtividade no Windows):** permite que o script seja executado pelo `pythonw.exe` sem abrir janela de console visível ao usuário.
- **Limpeza do log (`IGNORAR`):** descarta teclas modificadoras e de controle que geram ruído na leitura (`shift`, `ctrl_l`, `ctrl_r`, `alt_l`, `alt_r`, `caps_lock`, `cmd`).
- **Formatação de teclas especiais:** converte `space` em espaço, `enter` em quebra de linha (`\n`), `tab` em tabulação (`\t`), `backspace` em espaço e `esc` em `[ESC]`.

### Envio Automático por E-mail (`keylogger_email.py`)

O script [`keylogger_email.py`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/keylogger_email.py) evolui a captura mantendo as teclas em memória na variável global `log` e realizando exfiltração periódica:

- **Agendamento recorrente:** utiliza `threading.Timer(15, enviar_email)` para disparar o envio em intervalos regulares sem bloquear o listener de teclado.
- **Envio via SMTP:** conecta ao servidor `smtp.gmail.com` na porta `587` com `starttls()`, autentica com as credenciais configuradas no ambiente de teste e envia o conteúdo capturado com o assunto `"Dados capturados pelo keylogger"`, limpando o buffer `log` após a tentativa de envio.

> **Nota de segurança:** No código versionado no repositório, as variáveis `EMAIL_ORIGEM`, `EMAIL_DESTINO` e `SENHA_EMAIL` foram mantidas vazias (`""`) para evitar exposição de credenciais.

### Evidências dos Testes

1. **Registro prévio de captura em `log.txt` no Kali Linux** (expondo credenciais digitadas, trechos de texto, URL sensível e sequências `^C` / `^Z`):

![Arquivo log.txt aberto no nano exibindo teclas e credenciais capturadas](./Imagens/RansomwareTeste/logTextoAntes.png)

2. **Execução de `keylogger.pyw` no Windows**, capturando em tempo real o texto digitado no Bloco de Notas (`xd.txt`) para o arquivo `log.txt`:

![Execução do keylogger.pyw capturando digitação do Bloco de Notas em log.txt](./Imagens/KeylogTeste/1.png)

3. **Execução de `keylogger_email.py` no Windows**, demonstrando o envio automático das teclas digitadas diretamente para a caixa de entrada do Gmail:

![Execução do keylogger_email.py com recebimento do e-mail contendo as teclas capturadas](./Imagens/KeylogTeste/2.png)

---

## Reflexão sobre Defesa e Medidas de Prevenção

A simulação prática evidencia o quão simples pode ser, em termos de código, causar **indisponibilidade de dados** (ransomware) ou **vazamento silencioso de credenciais** (keylogger) quando um sistema não possui camadas adequadas de proteção. Abaixo estão as principais medidas de defesa em profundidade:

### 1. Antivírus / EDR (Detecção e Resposta em Endpoints)
- **Análise comportamental e heurística:** além de assinaturas tradicionais, soluções modernas de antivírus/EDR monitoram comportamentos anômalos, como processos Python desconhecidos realizando leitura e sobrescrita rápida de múltiplos arquivos (ransomware) ou registrando *hooks* globais de teclado e abrindo conexões SMTP em segundo plano (keylogger).
- **Controle de execução (*Application Allowlisting*):** restringir a execução de scripts `.py`, `.pyw` e binários não assinados em diretórios de usuário reduz significativamente a superfície de ataque.

### 2. Firewall e Monitoramento de Rede
- **Bloqueio de tráfego de saída (*egress filtering*):** firewalls bem configurados impedem que processos comuns da estação de trabalho iniciem conexões diretas com servidores SMTP externos (porta `587`/`465`) ou servidores de comando e controle (C2).
- **Inspeção e alertas:** monitorar picos incomuns de conexões de saída e bloqueio de movimentação lateral entre máquinas da rede local.

### 3. Sandboxing e Isolamento
- **Execução em ambiente isolado:** arquivos recebidos por e-mail ou baixados da internet devem ser abertos em *sandboxes* (ou máquinas virtuais descartáveis) para observar o comportamento antes de tocar o sistema principal.
- **Princípio do Menor Privilégio:** operar no dia a dia com contas sem privilégios administrativos limita o alcance de scripts maliciosos no sistema de arquivos e no registro/serviços do sistema operacional.
- **Isolamento de entrada no sistema:** em sistemas Linux modernos, o servidor gráfico **Wayland** restringe a captura global de teclado entre janelas, dificultando a ação de keyloggers simples baseados em X11.

### 4. Backups e Gestão de Credenciais
- **Regra de Backup 3-2-1:** manter 3 cópias dos dados, em 2 mídias diferentes, sendo ao menos **1 cópia offline ou imutável** — garantindo recuperação sem pagamento de resgate em caso de ransomware.
- **Cofres de senhas e MFA:** nunca armazenar senhas em arquivos de texto plano (como `senhas.txt`). Utilizar gerenciadores de senhas com preenchimento automático (que reduzem a digitação manual) combinados com **Autenticação Multifator (MFA/2FA)** para neutralizar senhas eventualmente capturadas.

### 5. Conscientização do Usuário
- **Educação contínua contra Engenharia Social e Phishing:** a maioria das infecções por ransomware e spyware começa com um clique em anexo malicioso, link falso ou execução de arquivo disfarçado (como um `.pyw` oculto). Treinar usuários para desconfiar de remetentes, extensões suspeitas e pedidos urgentes é uma das defesas mais eficazes.
