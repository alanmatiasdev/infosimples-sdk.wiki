#### Marcas

Pesquisa marcas no INPI e retorna os 100 primeiros resultados. Pode ser usada para encontrar registros de marcas e monitorar ativos de propriedade industrial. Aceita filtros por classe de Nice (`ncl`), tipo de pesquisa (`tipo`), busca textual (`pesquisa_textual`), pedidos vivos (`pedidos_vivos`) e paginação (`pagina`).

```typescript
client.inpi
  .marcas({
    marca: 'infosimples',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Processo de Registro de Marca (Completa)

Pesquisa os detalhes completos de um processo de registro de marca no INPI a partir do número do processo.

```typescript
client.inpi
  .marcasProcesso({
    numero_processo: '900000000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Processo de Registro de Marca (Resumida)

Pesquisa as informações básicas de um processo de registro de marca no INPI a partir do número do processo.

```typescript
client.inpi
  .marcasProcessoResumida({
    numero_processo: '900000000',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Marcas por CPF/CNPJ

Pesquisa marcas no INPI a partir do CPF ou CNPJ do titular. Suporta paginação (`pagina`).

```typescript
client.inpi
  .marcasTitular({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Patentes

Consulta a existência de patentes de uma pessoa física ou jurídica no INPI e retorna os 100 primeiros resultados.

```typescript
client.inpi
  .patentes({
    cnpj: '12345678000199',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```
