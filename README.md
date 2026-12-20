# Análise de Ransomware e Keylogger - Estudo Educacional

## 📋 Visão Geral

Este projeto é um **estudo educacional** sobre técnicas de cibersegurança, especificamente focado em ransomware e keyloggers. O objetivo é compreender como essas ameaças funcionam, seus mecanismos de operação e, principalmente, como se defender contra elas.

> ⚠️ **Aviso Legal**: Este código é fornecido apenas para fins educacionais e de pesquisa em ambientes controlados. Usar essas técnicas contra sistemas que você não possui permissão é ilegal.

---

## 🎯 Componentes do Projeto

### 1. Ransomware (`malware/`)

O ransomware é um tipo de malware que criptografa arquivos do sistema da vítima e exige um pagamento (resgate) para descriptografá-los.

#### Funcionamento do Código

```
ransoware.py
├── gerar_chave()              → Cria uma chave de criptografia
├── carregar_chave()           → Carrega a chave do arquivo
├── criptografar_arquivo()     → Criptografa um arquivo específico
├── encontrar_arquivos()       → Localiza arquivos no sistema
├── criar_mensagem_resgate()   → Cria mensagem de resgate para a vítima
└── main()                     → Orquestra todo o processo
```

#### Fluxo de Execução

1. **Geração de Chave**: O malware gera uma chave AES (Fernet) usando `cryptography.fernet`
2. **Localização de Arquivos**: Percorre o diretório `/test_files` recursivamente
3. **Criptografia**: Cada arquivo encontrado é criptografado em AES
4. **Mensagem de Resgate**: Cria um arquivo `mensagem_resgate.txt` informando a vítima
5. **Descriptografia**: Um script `descriptografar.py` permite recuperar os arquivos usando a chave

#### Arquivos Gerados

- `key.key` - Chave de criptografia AES (Fernet)
- `mensagem_resgate.txt` - Mensagem exibida à vítima
- Arquivos criptografados em `test_files/`

---

## 🔐 Análise de Segurança: AES vs RSA

### ⚠️ **NOTA CRÍTICA SOBRE O MALWARE**

**Problema de Segurança do Código Atual:**

O ransomware educacional utiliza **AES (Fernet)** com a chave gerada e armazenada **na máquina da vítima**. Isso é extremamente inseguro do ponto de vista do atacante.

#### Por que AES é inadequado para ransomware real:

| Aspecto | AES (Código Atual) | RSA (Ransomware Real) |
|--------|-------------------|----------------------|
| **Local da Chave** | Gerada na máquina vítima | Gerada no servidor do atacante |
| **Dificuldade de Recuperação** | ⚠️ TRIVIAL - Chave está na máquina | ✅ Praticamente IMPOSSÍVEL |
| **Segurança** | Muito fraca para ataques reais | Forte - usa criptografia assimétrica |
| **Descriptografia sem Chave Privada** | Possível (apenas obter arquivo `.key`) | Impossível (matemática RSA) |

#### Comparação Técnica:

**Cenário com AES (Código Educacional):**
```
1. Malware gera chave AES: key = Fernet.generate_key()
2. Malware salva chave localmente: key.key
3. Arquivos são criptografados com essa chave
4. Vítima (ou especialista em segurança) pode simplesmente:
   - Encontrar o arquivo key.key
   - Usar descriptografar.py com a chave
   - RECUPERAR TODOS OS DADOS SEM PAGAR
```

**Cenário com RSA (Ransomware Real):**
```
1. Servidor do atacante gera par de chaves: (chave_privada, chave_pública)
2. Chave pública é embutida no malware
3. Malware gera chave AES aleatória na vítima
4. Malware criptografa a chave AES com RSA (chave pública)
5. Arquivos são criptografados com AES
6. Chave AES criptografada é armazenada/enviada
7. Vítima enfrenta:
   - Chave AES está criptografada com RSA (chave pública)
   - Não tem acesso à chave privada do atacante
   - Sem a chave privada, é matematicamente IMPOSSÍVEL recuperar a chave AES
   - Sem a chave AES, é IMPOSSÍVEL descriptografar os arquivos
```

#### Por que RSA é Escolhido por Atacantes Reais:

- **Criptografia Assimétrica**: Usa par de chaves (pública/privada)
- **Chave Privada Segura**: Mantida apenas no servidor do atacante
- **Irrecuperável**: Sem acesso à chave privada, é impossível recuperar dados
- **Rsa-4096**: Chaves de 4096 bits não podem ser quebradas por força bruta com tecnologia atual

---

## 🔤 Keylogger (`keylogger/`)

O keylogger é um programa que monitora e registra todas as teclas digitadas pelo usuário.

#### Funcionamento do Código

```python
from pynput import keyboard

def on_press(key):
    # Captura cada pressionamento de tecla
    # Salva em arquivo keylogger.txt
    # Trata caracteres especiais (Space, Enter, Backspace, etc)
```

#### Arquitetura

| Componente | Função |
|-----------|--------|
| `pynput.keyboard.Listener` | Listener global de teclado |
| `on_press(key)` | Callback executada em cada tecla |
| `keylogger.txt` | Arquivo de log de teclado |
| `keyboard.Key` | Enumeração de teclas especiais |

#### Fluxo de Captura

1. Listener é iniciado e aguarda eventos de teclado
2. Cada pressionamento dispara `on_press()`
3. Se for caractere normal, escreve diretamente
4. Se for especial (Space, Enter, etc), trata com match/case
5. Registra tudo em `keylogger.txt`

#### Versões Incluídas

- `keylogger.py` - Versão básica com output em arquivo
- `keylogger_email.py` - Versão avançada com envio de logs por email

---

## ⚠️ NOTA CRÍTICA SOBRE O KEYLOGGER

### **Limitação em Sistemas Operacionais Modernos**

**O código do exemplo NÃO funciona em sistemas modernos que implementam bloqueios de listeners globais de teclado.**

#### Ambientes Afetados:

| SO | Versão | Status | Motivo |
|-----|--------|--------|--------|
| Linux (Wayland) | 23.04+ | ❌ **Não Funciona** | Wayland bloqueia listeners globais por segurança |
| Linux (X11) | Todas | ✅ Funciona | X11 permite acesso global a eventos |
| Windows | 10/11 | ✅ Funciona (com admin) | Requer privilégios de administrador |
| macOS | 10.15+ | ⚠️ Parcial | Requer permissões no System Preferences |

#### Por que Wayland Bloqueia Keyloggers:

**Wayland** é o novo servidor de exibição Linux que substituiu o X11. Ele implementa:

1. **Isolamento de Eventos**: Cada aplicação só recebe eventos do seu próprio window
2. **Sem Listeners Globais**: Impossível capturar teclado quando outro programa tem foco
3. **Sandboxing**: Aplicações não têm acesso direto ao hardware de entrada
4. **Segurança por Design**: Protege contra keyloggers por padrão

**Exemplo de Erro com Wayland:**
```python
# Wayland NÃO permite isso:
with keyboard.Listener(on_press=on_press) as listener:
    listener.join()
# Resultado: Listener funciona apenas com a janela do terminal aberta
# ou pode não funcionar completamente
```

#### Verificar qual Display Server está em uso:

```bash
# No Linux, verifique:
echo $XDG_SESSION_TYPE
# Se retornar "wayland" → Keylogger terá limitações
# Se retornar "x11" → Keylogger funciona normalmente
```

#### Alternativas Modernas (Em Wayland):

Para capturar entrada em Wayland, seria necessário:

1. **Integração com Compositor**: Usar protocolo Wayland direto (muito complexo)
2. **Hooks em Nível de Aplicação**: Monitorar apenas uma aplicação específica
3. **Captura por Polkit**: Usar privilégios elevados e interfaces de sistema
4. **Análise de Logs do Sistema**: Monitorar `/var/log/` em vez de hardware

---

## 📊 Comparação de Técnicas

### Ransomware Educacional vs Real

```
┌─────────────────────────────────────────────────────────────┐
│                    RANSOMWARE EDUCACIONAL                    │
├─────────────────────────────────────────────────────────────┤
│ Chave: AES gerada localmente                                │
│ Segurança: Muito fraca (apenas para aprender)               │
│ Recuperação: Trivial (arquivo .key está visível)            │
│ Uso: Apenas em ambientes controlados/lab                    │
│ Risco: Mínimo (pode ser facilmente revertido)               │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                     RANSOMWARE REAL                          │
├─────────────────────────────────────────────────────────────┤
│ Chave: RSA (chave privada no servidor do atacante)          │
│ Segurança: Muito forte (criptografia assimétrica)           │
│ Recuperação: Impossível sem pagar o resgate                 │
│ Uso: Ataques reais contra empresas/indivíduos               │
│ Risco: Crítico (causa perdas financeiras)                   │
└─────────────────────────────────────────────────────────────┘
```

### Keylogger Educacional vs Real

```
┌──────────────────────────────────────────────────────────┐
│              KEYLOGGER EDUCACIONAL (pynput)               │
├──────────────────────────────────────────────────────────┤
│ Método: Listener global de teclado (Python)              │
│ Suporte: X11 completo, Wayland limitado                 │
│ Detecção: Fácil (processo Python visível)               │
│ Funcionalidade: 100% em X11, ~20% em Wayland           │
└──────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────┐
│                KEYLOGGER REAL (Produção)                 │
├──────────────────────────────────────────────────────────┤
│ Método: Hooks em nível de kernel/driver                 │
│ Suporte: Funciona em qualquer SO (com privilégios)      │
│ Detecção: Muito difícil (kernel-level)                 │
│ Funcionalidade: 100% independente do SO                 │
└──────────────────────────────────────────────────────────┘
```

---

## 🛡️ Medidas de Defesa

### Contra Ransomware

1. **Backups Regulares**: Dados em múltiplos locais (offline)
2. **Isolamento de Rede**: Limitar acesso entre máquinas
3. **Whitelist de Executáveis**: Apenas programas confiados
4. **Monitoramento de Arquivos**: Detectar alterações em massa
5. **EDR (Endpoint Detection)**: Ferramentas de segurança avançadas

### Contra Keyloggers

1. **Virtual Keyboard**: Usar teclado virtual para senhas
2. **Two-Factor Authentication**: Mesmo com teclado capturado, precisa 2º fator
3. **Sandbox**: Executar programas suspeitos isoladamente
4. **Network Monitoring**: Detectar transmissão de logs
5. **Wayland**: Usar Wayland que bloqueia listeners globais
6. **AntiVirus**: Detectar e remover malware

---

## 📁 Estrutura do Projeto

```
ransomware-teste/
├── README.md                    # Este arquivo
├── malware/
│   ├── ransoware.py            # Código principal do ransomware
│   ├── descriptografar.py       # Script para descriptografar
│   ├── key.key                 # Chave AES (gerada ao executar)
│   ├── mensagem_resgate.txt    # Mensagem de resgate
│   └── test_files/             # Diretório com arquivos de teste
├── keylogger/
│   ├── keylogger.py            # Keylogger básico
│   ├── keylogger_email.py      # Keylogger com envio de email
│   └── keylogger.txt           # Arquivo de log (gerado ao executar)
└── pyrightconfig.json          # Configuração do type checker
```

---

## 🚀 Como Usar (Em Ambiente Controlado)

### Testar Ransomware

```bash
# Preparar ambiente
mkdir -p malware/test_files
echo "Arquivo de teste 1" > malware/test_files/arquivo1.txt
echo "Arquivo de teste 2" > malware/test_files/arquivo2.txt

# Executar ransomware
cd malware
python3 ransoware.py

# Verificar se arquivos foram criptografados
cat test_files/arquivo1.txt  # Mostrará conteúdo ilegível

# Descriptografar
python3 descriptografar.py

# Verificar se dados foram recuperados
cat test_files/arquivo1.txt  # Deve exibir conteúdo original
```

### Testar Keylogger

```bash
# Executar (em Linux com X11)
cd keylogger
python3 keylogger.py

# Digite algo no terminal ou em outro aplicativo
# Verifique o arquivo de log
cat keylogger.txt
```

---

## 📚 Conceitos de Segurança Abordados

| Conceito | Explicação |
|----------|-----------|
| **Criptografia Simétrica (AES)** | Mesma chave para criptografar e descriptografar |
| **Criptografia Assimétrica (RSA)** | Chave pública para criptografar, privada para descriptografar |
| **Fernet** | Implementação de AES em Python (cryptography library) |
| **Ransomware** | Malware que sequestra dados através de criptografia |
| **Keylogger** | Programa que registra teclado |
| **Listener Global** | Captura eventos de entrada em todo o sistema |
| **Wayland** | Novo servidor gráfico do Linux com melhor segurança |
| **X11** | Servidor gráfico legado do Linux |
| **EDR** | Endpoint Detection and Response (antivírus moderno) |

---

## ⚖️ Questões Éticas e Legais

Este projeto é **estritamente educacional**. Usar essas técnicas sem permissão é:

- ❌ Ilegal em praticamente todas as jurisdições
- ❌ Prejudicial a indivíduos e organizações
- ❌ Passível de prisão e multas pesadas
- ✅ Permitido apenas em ambientes de teste com consentimento

**Use esse conhecimento para:**
- 🔒 Defender sistemas contra ataques
- 📖 Educar-se sobre segurança
- 🎓 Aprender conceitos de criptografia
- 🛡️ Trabalhar em defesa cibernética

---

## 🔗 Recursos Adicionais

### Bibliotecas Utilizadas
- [cryptography](https://cryptography.io/) - Criptografia em Python
- [pynput](https://pynput.readthedocs.io/) - Controle de entrada/saída

### Leitura Recomendada
- **Ransomware**: CISA Ransomware Guidance
- **Criptografia**: "Cryptography Engineering" - Ferguson, Schneier, Kohno
- **Wayland**: Wayland Documentation
- **Segurança Linux**: SANS Institute Resources

### Ferramentas de Análise
- **VirusTotal** - Análise de malware
- **Wireshark** - Análise de rede
- **Ghidra** - Análise de código reverso

---

## 📝 Notas Finais

Este projeto demonstra por que a segurança é importante:

1. **AES é fraco para ransomware** porque a chave está na máquina da vítima
2. **RSA é forte para ransomware** porque apenas o atacante tem a chave privada
3. **Keyloggers funcionam mal em Wayland** porque o SO bloqueia listeners globais
4. **Defesa é essencial** - Backups, isolamento, monitoramento

Entender essas técnicas é o primeiro passo para se defender contra elas.

---

**Versão**: 1.0  
**Data**: 2024  
**Propósito**: Educacional - Estudo de Segurança Ofensiva e Defensiva
