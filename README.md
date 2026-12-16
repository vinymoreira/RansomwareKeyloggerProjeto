# Simulação de Malwares em Python: Ransomware e Keylogger (Ambiente Seguro)

> **Aviso Legal e Ético:** Todos os códigos e testes documentados neste repositório foram executados exclusivamente em **ambiente controlado de laboratório**, utilizando arquivos fictícios e contas de teste, com finalidade estritamente educacional e de conscientização em Segurança da Informação.

Este projeto documenta a implementação prática, os testes realizados e a análise defensiva do desafio de simulação de malwares em Python, utilizando como base os códigos disponibilizados pela **professora Isadora Ferrão**, com capturas de tela e evidências produzidas durante a execução em laboratório.

---

## Sumário

1. [Estrutura do Repositório](#estrutura-do-repositório)
2. [Ransomware Simulado](#ransomware-simulado)
   - [Criptografia (`ransoware.py`)](#criptografia-ransowarepy)
   - [Descriptografia (`descriptografar.py`)](#descriptografia-descriptografarpy)
   - [Evidências dos Testes](#evidências-dos-testes)
3. [Keylogger Simulado](#keylogger-simulado)
   - [Captura de Teclas e Furtividade (`keylogger.pyw`)](#captura-de-teclas-e-furtividade-keyloggerpyw)
   - [Envio Automático por E-mail (`keylogger_email.py`)](#envio-automático-por-e-mail-keylogger_emailpy)
   - [Evidências dos Testes](#evidências-dos-testes-1)
4. [Medidas de Prevenção](#medidas-de-prevenção)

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
│       └── execucaoCodigoRansowarePython.png.png
└── README.md
```

---

## Ransomware Simulado

### Criptografia (`ransoware.py`)

Para simular um ataque sem comprometer dados reais, foram utilizados arquivos fictícios dentro do diretório [`test_files`]. Qualquer arquivo que esteja dentro desde diretório será criptografado ao executar o script [`ransoware.py`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/ransoware.py).
Foram criados dois arquivos .txt [`dados_confidenciais`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/dados_confidenciais) e [`senhas.txt`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/senhas.txt) para a demonstração.
No fim da execução do script é criado um arquivo [`LEIA ISSO.txt`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/LEIA%20ISSO.txt) simulando a exigência de pagamento para liberação da chave.

### Descriptografia (`descriptografar.py`)

O script [`descriptografar.py`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/descriptografar.py) realiza o processo inverso para restauração controlada dos dados no laboratório. Assim todos os arquivos que estavam criptografados retornam ao estado original. Este script foi executado ao fim dos testes documentados abaixo.

### Evidências dos Testes

1. **Estado original antes da criptografia**:
    >OBS: Não foi capturado imagem do estado original do arquivo [`senhas.txt`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/senhas.txt) porém é o mesmo que se encontra no diretório [`test_files`], nas imagens [`RansomwareTeste`] o nome da imagem do estado original do arquivo [`dados_confidenciais`](./CodigosProfessoraIsadoraFerrao/MALWARE/MALWARE/test_files/dados_confidenciais) esta como [`ArquivoSenhasAntes.png`](./Imagens/RansomwareTeste/ArquivoSenhasAntes.png).

![Conteúdo original do arquivo senhas.txt antes da criptografia](./Imagens/RansomwareTeste/ArquivoSenhasAntes.png)

2. **Execução do script `ransoware.py`:**

![Execução do script ransoware.py exibindo confirmação no terminal](./Imagens/RansomwareTeste/execucaoCodigoRansowarePython.png)

3. **Arquivos após a criptografia**:
  
| `dados_confidenciais` criptografado | `senhas.txt` criptografado |
| :---: | :---: |
| ![dados_confidenciais criptografado](./Imagens/RansomwareTeste/ArquivoDadosConfidenciaisDepoispng.png) | ![senhas.txt criptografado](./Imagens/RansomwareTeste/ArquivoSenhasDepois.png) |

---

## Keylogger Simulado

### Captura de Teclas e Furtividade (`keylogger.pyw`)

O script [`keylogger.pyw`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/keylogger.pyw) usa `pynput.keyboard.Listener` para interceptar eventos de teclado e registrar o que é digitado em [`log.txt`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/log.txt).


### Envio Automático por E-mail (`keylogger_email.py`)

O script [`keylogger_email.py`](./CodigosProfessoraIsadoraFerrao/Keylogger/Keylogger/keylogger_email.py) evolui a captura mantendo as teclas em memória na variável global `log` e realizando exfiltração periódica.
Utilizando envio via SMTP, é realizado autenticação de credenciais e envia automaticamente em intervalos regulares para o e-mail configurado nas variáveis `EMAIL_ORIGEM`, `EMAIL_DESTINO` e `SENHA_EMAIL`.

### Evidências dos Testes

1. **Execução de `keylogger.pyw`, capturando em tempo real o texto digitado para o arquivo `log.txt`:

![Execução do keylogger.pyw capturando digitação do Bloco de Notas em log.txt](./Imagens/KeylogTeste/1.png)

2. **Execução de `keylogger_email.py`, demonstrando o envio automático das teclas digitadas diretamente para a caixa de entrada do Gmail:

![Execução do keylogger_email.py com recebimento do e-mail contendo as teclas capturadas](./Imagens/KeylogTeste/2.png)

---

## Medidas de Prevenção

A simulação prática evidencia o quão simples pode ser, em termos de código, causar **indisponibilidade de dados** (ransomware) ou **vazamento silencioso de credenciais** (keylogger) quando um sistema não possui camadas adequadas de proteção. Abaixo estão as principais medidas de defesa em profundidade:

### 1. Antivírus e Firewall atualizados
- Além de assinaturas tradicionais, soluções modernas de antivírus monitoram comportamentos anômalos, como processos Python desconhecidos realizando leitura e sobrescrita rápida de múltiplos arquivos (ransomware) ou registrando *hooks* globais de teclado e abrindo conexões SMTP em segundo plano (keylogger).
- Restringe a execução de scripts `.py`, `.pyw` e binários não assinados em diretórios de usuário.
- Firewalls bem configurados impedem que processos comuns da estação de trabalho iniciem conexões diretas com servidores SMTP externos.


### 2. Monitoramento de comportamento dos aplicativos
- Programas que acessam vários arquivos e os modificam, como no caso do ransomware, podem ser detectados facilmente por soluções de monitoramento com IA e bloqueados mesmo sem a detecção de um antivírus.

### 3. Conscientização do Usuário
- A maioria das infecções por ransomware e spyware começa com um clique em anexo malicioso, link falso ou execução de arquivo disfarçado (como um `.pyw` oculto). Treinar usuários para desconfiar de remetentes, extensões suspeitas e pedidos urgentes é uma das defesas mais eficazes.


### 4. Ambiente Controlado

- Arquivos recebidos por e-mail ou baixados da internet devem ser abertos em *sandboxes* (ou máquinas virtuais descartáveis) para observar o comportamento antes de tocar o sistema principal.
- Testes também devem ser realizados sob os mesmos critérios do item anterior, para evitar que dados importantes sejam acidentalmente comprometidos.

### 5. Backups e Gestão de Credenciais
- Manter cópias dos dados, em mídias diferentes, garantindo recuperação sem pagamento de resgate em caso de ransomware.
- Utilizar gerenciadores de senhas com preenchimento automático (que reduzem a digitação manual) combinados com Autenticação Multifator para neutralizar senhas eventualmente capturadas.
