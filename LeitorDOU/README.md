#  Buscador de Palavras no Diário Oficial da União (DOU)

Este projeto é um script em Python que acessa o **Diário Oficial da União (DOU)** via plataforma INLABS, permitindo buscar palavras-chave dentro das publicações e exibir informações relevantes.

---

##  Funcionalidades

-  Login seguro via INLABS  
-  Busca por múltiplas palavras-chave  
-  Adição dinâmica de palavras pelo usuário  
-  Busca por intervalo de datas  
-  Ignora finais de semana e dias sem publicação  
-  Contagem de ocorrências (total e por palavra)  
-  Tratamento de erros (conexão, XML, arquivos ZIP)  
-  Destaque das palavras encontradas no texto  

---

##  Tecnologias utilizadas

- Python 3.10+  
- requests  
- xml.etree.ElementTree  
- zipfile  
- re  
- datetime  
- getpass  

---

##  Pré-requisitos

- Python 3.10+
- requests

  ```bash
  pip install requests
  ```
  
---

##  Instalação

###  Clone o repositório:

```bash
git clone https://github.com/IgorAffonsoIA/Repositorio-GSK-Comex.git
cd Repositorio-GSK-Comex
```

OU

### Baixar o executável *`LeitorDOU.exe`*

---

##  Como usar

Após clonar o repositório e executar o script OU após baixar o excutável e executar:

###  Passo a passo

1) Digite seu email e senha do INLABS
2) Adicione palavras extras a serem procuradas no DOU (ou digite *`n`* para não adicionar nenhuma palavra)
3) Informe o intervalo de datas no formato DD/MM/AAAA)
4) O sistema fará a busca automaticamente


Exemplo de uso:

```bash
Digite seu email do INLABS: usuario@email.com
Digite sua senha: ********

Adicione palavras extras para busca.
Digite 'n' para finalizar.

Palavra: decreto
Palavra: resolução
Palavra: n

Digite a data INICIAL (DD/MM/AAAA): 01/03/2026
Digite a data FINAL (DD/MM/AAAA): 05/03/2026
```

Exemplo de saída: 

```bash
========== RESULTADO DA BUSCA ==========

Total de ocorrências: 5

Ocorrências por palavra:

ANVISA: 2
GLAXOSMITHKLINE: 1
decreto: 1
resolução: 1
```

---

##  Configurações

###  Seções do DOU

```py
tipo_dou = "DO1 DO1E"
```

####  Possíveis valores:

- DO1 = Seção 1
- DO2 = Seção 2
- DO3 = Seção 3
- DO1E, DO2E e DO3E = Edições extras das respectivas seções

---

##  Observações

- É necessário acesso ao INLABS (criação de conta no <https://inlabs.in.gov.br/acessar.php>
- O login é feito via seção automática (cookie)
- Alguns dias podem não ter publicação (fins de semana ou feriados)
- O processamento é temporário (em memória)
- Não é realizado o armazenamento dos aqruivos em disco

---

## Segurança

- A senha não aparece no terminal
- Nenhuma credencial é salva
- Sessão autenticada temporária
