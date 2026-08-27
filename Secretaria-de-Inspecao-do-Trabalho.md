#### Trabalho Escravo

Consulta se um CPF ou CNPJ está presente no cadastro de empregadores que tenham submetido trabalhadores a condições análogas à de escravo, organizada pela SIT (Secretaria de Inspeção do Trabalho). Esta é uma consulta offline baseada em uma lista publicada pela SIT de tempos em tempos.

```typescript
client.sit
  .trabalhoEscravo({
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### CAEPI

Consulta de Certificado de Aprovação de Equipamento de Proteção Individual (CAEPI) da Secretaria de Inspeção do Trabalho (SIT). Pode ser usada para verificar a validade de certificados de equipamentos de proteção individual.

```typescript
client.sit
  .caepi({
    ca: '00000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
