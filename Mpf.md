#### Amazônia Protege

Emite uma certidão de existência de Ação Civil Pública relacionada a desmatamento de regiões protegidas da Amazônia no portal Amazônia Protege do Ministério Público Federal (MPF). Útil para criação de dossiês, processos de KYC e para determinar se uma empresa ou pessoa é ré em crimes de desmatamento.

```typescript
client.mpf
  .amazoniaProtege({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `cnpj`, `cpf`.

#### Certidão Negativa

Consulta a Certidão Negativa relacionada ao Ministério Público Federal (MPF). Pode ser usada na criação de dossiês, em processos de KYC e em licitações, concorrências, cadastros ou homologações diante de fornecedores, bancos e modelos de análise de crédito.

```typescript
client.mpf
  .certidaoNegativa({
    cpf: '12345678909',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

Campos aceitos (todos opcionais): `cnpj`, `cpf`.

#### Processos

Consulta o andamento de processos e documentos existentes no Ministério Público Federal (MPF), retornando até 10 processos ordenados por data. Pode ser usada para criação de dossiês, processos de KYC e acompanhamento de processos no MPF.

```typescript
client.mpf
  .processos({
    query: 'empresa exemplo',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
