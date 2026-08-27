#### Celular Legal

Consulta a situação legal de um aparelho de telefone celular utilizando o IMEI. Pode ser usado para validar se um aparelho celular está regular ou não.

```typescript
client.anatel
  .celularLegal({
    imei: '123456789012345',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
