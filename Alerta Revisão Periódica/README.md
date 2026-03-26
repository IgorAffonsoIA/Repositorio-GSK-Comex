# Fluxo: Alerta Revisão Periódica

Fluxo Power Automate que monitora diariamente uma planilha Excel e envia alertas automáticos por e-mail quando documentos estão próximos do vencimento para revisão periódica.

---

## Visão Geral

| Campo               | Detalhe                                                   |
|---------------------|-----------------------------------------------------------|
| **Nome do fluxo**   | Alerta Revisão Periódica                                  |
| **Plataforma**      | Microsoft Power Automate                                  |
| **Criado em**       | 10/02/2026                                                |
| **Gatilho**         | Recorrência diária às 09h (horário de Brasília)           |
| **Fonte de dados**  | Excel Online (SharePoint/Teams)                           |
| **Notificações**    | Office 365 Outlook                                        |

---

## Como Funciona

```
[Recorrência Diária - 09h]
        │
        ▼
[Listar linhas da planilha Excel]
        │
        ▼
[Para cada documento na tabela]
        │
        ▼
[Prazo Remanescente ≤ 90, 60, 30 ou 7 dias?]
       / \
     Sim   Não
      │     │
      ▼     └──► (ignora)
[Enviar e-mail de alerta]
```

### Etapas detalhadas

1. **Gatilho — Recorrência**
   - Executa **uma vez por dia**, todos os dias, às **09:00 (Horário de Brasília / E. South America Standard Time)**.

2. **Listar linhas da planilha**
   - Lê todas as linhas da tabela `{11065138-9382-4C0A-A521-EB71E190D3BC}` do arquivo:
     > `/General/Base - Revisão periódica de documentos Atualizado (Comex).xlsx`
   - O arquivo está armazenado em um grupo do Microsoft Teams/SharePoint.

3. **Loop — Aplicar a cada linha**
   - Itera sobre todos os documentos retornados pela planilha.

4. **Condição — Verificar prazo**
   - Verifica se o campo `Prazo Remanescente (Dias)` é **menor ou igual a** um dos limiares: **90, 60, 30 ou 7 dias**.
   - Se **qualquer uma** das condições for verdadeira, o e-mail é enviado.

5. **Enviar e-mail de alerta**
   - Dispara um e-mail via Outlook com as informações do documento em vencimento.

---

## E-mail Enviado

**Para:**
- `bianca.x.brandao@gsk.com`
- `br.gskbr@gsk.com`
- `comex_tradecompliance_br@gsk.com`

**Assunto:**
```
Alerta Revisão Periódica - {Document Name}
```

**Corpo (exemplo):**
```
O documento {Document Name} está prestes a vencer. A seguir as informações 
referentes a esse documento:

Número do documento: {Document Number}
Data para revisão periódica: {Next Periodic Review Date}
Dias para vencimento: {Prazo Remanescente (Dias)}
```

> A data de revisão é formatada automaticamente para `dd/MM/yyyy` com conversão de fuso horário (UTC → Brasília), suportando tanto datas ISO quanto datas serializadas no formato numérico do Excel.

---

## Colunas Esperadas na Planilha

| Coluna                      | Descrição                                         |
|-----------------------------|---------------------------------------------------|
| `Document Name`             | Nome do documento                                 |
| `Document Number`           | Número/código identificador do documento          |
| `Next Periodic Review Date` | Data da próxima revisão (ISO 8601 ou serial Excel)|
| `Prazo Remanescente (Dias)` | Número de dias até o vencimento (valor inteiro)   |

---

## Conexões Necessárias

| Conector                  | Finalidade                          |
|---------------------------|-------------------------------------|
| **Excel Online (Business)**| Leitura da planilha de documentos   |
| **Office 365 Outlook**    | Envio dos e-mails de alerta         |

> Ao importar o fluxo, será necessário reconectar ambos os conectores com uma conta que tenha acesso ao arquivo Excel e permissão para enviar e-mails pelo Outlook.

---

## Como Importar

1. Acesse o [Power Automate](https://make.powerautomate.com/).
2. Vá em **Meus Fluxos → Importar → Importar Pacote (Legado)**.
3. Faça upload do arquivo `.zip`.
4. Reconecte os dois conectores (**Excel Online** e **Office 365 Outlook**) com suas credenciais.
5. Confirme a importação e ative o fluxo.

---

## Observações

- O fluxo envia alerta a partir de **90 dias** de antecedência, com reenvio em cada execução diária enquanto o prazo permanecer dentro dos limiares (90, 60, 30 ou 7 dias). Considere adicionar lógica de deduplicação caso o volume de e-mails seja elevado.
- O campo `Prazo Remanescente (Dias)` deve ser calculado na própria planilha (ex.: `=HOJE() - [Next Periodic Review Date]`), pois o fluxo apenas lê o valor, não o calcula.
- O fuso horário utilizado é **E. South America Standard Time (GMT-3, Brasília)**.
