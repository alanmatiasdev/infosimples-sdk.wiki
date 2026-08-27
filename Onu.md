#### Sanções

Pesquisa indivíduos e entidades presentes na lista de sanções do Conselho de Segurança da Organização das Nações Unidas (ONU). Útil para criação de dossiês e para processos de KYC (Know Your Customer). O parâmetro opcional `min_score` (0 a 100) filtra os resultados por relevância mínima.

```typescript
client.onu
  .sancoes({
    query: 'Osama Bin Laden',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
