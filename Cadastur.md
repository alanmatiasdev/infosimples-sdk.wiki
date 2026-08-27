#### Prestadores

Consulta prestadores de serviços turísticos no Cadastur do Ministério do Turismo. Pode ser usada para verificar ou monitorar as situações de prestadores de serviços turísticos, ou para criação de dossiês e processos de KYC (Know Your Customer, ou, Conheça Seu Cliente).

```typescript
client.cadastur
  .prestadores({
    uf: 'SP',
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
