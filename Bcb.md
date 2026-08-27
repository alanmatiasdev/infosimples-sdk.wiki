#### Cotações

Retorna a tabela de cotações de fechamento PTAX disponibilizada pelo Banco Central do Brasil (BCB). Pode ser usada para consultar as cotações de fechamento PTAX das moedas divulgadas pelo Banco Central do Brasil.

```typescript
client.bcb
  .cotacoes({
    data: '2026-08-26',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Quando `data` não é informada, é utilizada a data mais recente disponível.

#### Valores a Receber

Realiza uma consulta no Banco Central do Brasil (BCB) e retorna os valores a receber. Pode ser usada para verificar se existem valores para receber junto ao Banco Central do Brasil.

```typescript
client.bcb
  .valoresReceber({
    cpf: '000.000.000-00',
    data_nascimento: '1990-01-01',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`cpf` deve ser informado em conjunto com `data_nascimento`, e `cnpj` em conjunto com `data_abertura_empresa`.
