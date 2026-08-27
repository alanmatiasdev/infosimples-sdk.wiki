#### Offshore Leaks

Retorna os 100 primeiros resultados da pesquisa no banco de dados de empresas internacionais, possivelmente suspeitas de fraude, mantido pelo International Consortium of Investigative Journalists (ICIJ). Útil para criação de dossiês e para processos de KYC (Know Your Customer). O parâmetro opcional `country` restringe a busca a um país.

```typescript
client.icij
  .offshoreLeaks({
    query: 'Acme Holdings',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
