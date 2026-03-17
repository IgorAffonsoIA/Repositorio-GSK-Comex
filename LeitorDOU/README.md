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

##  Instalação

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
cd seu-repositorio
