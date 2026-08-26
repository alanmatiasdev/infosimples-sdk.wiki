#### Busca de empresas por CNPJ

```typescript
client.receitaFederal
  .cnpj({
    cnpj: '00.000.000/0000-00',
    origem: 'web',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

O campo origem é opcional.

#### PGFN (CND Federal)

Emite a Certidão de Débitos Relativos a Créditos Tributários Federais e à Dívida Ativa da União a partir do número de CNPJ ou CPF.

```typescript
client.receitaFederal
  .pgfn({
    cpf: '000.000.000-00',
    preferencia_emissao: '2via',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Alternativamente você pode usar o CNPJ para a busca. O campo preferencia_emissao é opcional.
