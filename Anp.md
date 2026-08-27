#### Base de Distribuição

Consulta bases de distribuição e Transportador-Revendedor-Retalhista (TRR) autorizados no portal da ANP (Agência Nacional do Petróleo, Gás Natural e Biocombustíveis). Pode ser usada para prevenir fraudes, confirmando o tipo, quantidade, situação e capacidade das unidades de instalação de acordo com o CNPJ informado, e em gestão cadastral e fiscal de pessoas jurídicas.

`tipo_instalacao` deve ser um dos valores: `asfaltos`, `aviacao`, `combustiveis`, `liquefeitos`, `solventes` ou `trr`.

```typescript
client.anp
  .baseDistribuicao({
    cnpj: '00.000.000/0000-00',
    tipo_instalacao: 'combustiveis',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Instalações do SIMP

Consulta a base pública de instalações do Sistema de Informações de Movimentação de Produtos (SIMP) no portal da ANP. Pode ser usada para prevenir fraudes, confirmando movimentações de produtos da instalação de acordo com o CNPJ informado.

```typescript
client.anp
  .instalacoesSimp({
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

#### Postos

Através do CNPJ é possível consultar os dados de postos revendedores do Brasil. Pode ser usada em gestão cadastral e fiscal de pessoas físicas e jurídicas e seus respectivos postos, ou para criação de dossiês e processos de KYC (Know Your Customer, ou, Conheça Seu Cliente).

```typescript
client.anp
  .postos({
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`cnpj` é opcional.

#### Revendas GLP

Através do CNPJ é possível consultar os dados de revendas GLP do Brasil. Pode ser usada em gestão cadastral e fiscal de pessoas físicas e jurídicas e seus respectivos postos, ou para criação de dossiês e processos de KYC (Know Your Customer, ou, Conheça Seu Cliente).

```typescript
client.anp
  .revendas({
    cnpj: '00.000.000/0000-00',
  })
  .then(response => {
    console.log(response);
  })
  .catch(error => {
    console.log(error);
  });
```

`cnpj` é opcional.
