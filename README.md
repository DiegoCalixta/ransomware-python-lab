# ransomware-python-lab

# Simulação de Ransomware e Keylogger em Python 


Demonstração de duas ameaças digitais em ambiente de teste, com registro dos experimentos e recomendações de prevenção.

## Ambiente

- Linguagem: Python
- Bibliotecas: `cryptography` e `pynput`
- Execução: ambiente local de testes, utilizando arquivos fictícios.

## 1. Simulação de Ransomware

O script `MALWARES/Ransomware.py` gera uma chave Fernet, criptografa os arquivos encontrados em `TEST.FILES` e cria uma mensagem de resgate (`LEIA ME.txt`).

Para recuperar os arquivos, o script `MALWARES/descriptografar.py` utiliza a chave salva em `chave.key`.

**Arquivos utilizados:** `Ransomware.py`, `descriptografar.py`, `chave.key`, `LEIA ME.txt` e a pasta `TEST.FILES`.

## 2. Simulação de Keylogger

O script `KEYLOGGER/keylogger.pyw` utiliza a biblioteca `pynput` para registrar teclas pressionadas no arquivo `log.txt`. O código trata caracteres comuns e algumas teclas especiais, como Espaço, Enter, Tab e Esc.

O registro demonstra como essa ameaça pode expor informações digitadas pelo usuário.

## Recomendações de prevenção

- Utilizar antivírus atualizado.
- Manter firewall ativo e restringir conexões desnecessárias.
- Analisar arquivos suspeitos em sandbox ou máquina virtual.
- Manter backups atualizados e testados.
- Evitar links, anexos e programas de origem desconhecida.
- Utilizar senhas fortes e autenticação em duas etapas.

## Estrutura do repositório

```text
├── Images/
│   ├── keylogger1.png
│   ├── ransomware1.png
│   └── ransomware2.png
├── KEYLOGGER/
│   ├── keylogger.pyw
│   └── log.txt
└── MALWARES/
    ├── chave.key
    ├── descriptografar.py
    ├── LEIA ME.txt
    ├── Ransomware.py
    └── TEST.FILES/
        ├── dados_confid
        └── senhas.txt
```

## Aviso

Projeto desenvolvido para fins educacionais. Execute os testes somente em ambiente isolado, com arquivos fictícios.
