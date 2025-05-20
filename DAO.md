[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> DAO

# DAO
Classes para facilitar comunicação entre cliente e servidor através de Data Access Objects (DAO)

Delphi:
 - DAO.REST:
 Objeto de acesso a dados baseado nos componentes REST Http nativos da IDE Delphi. Capaz de consumir requisições e automaticamente mapear uma MemTable ou uma Grid (FMX).
Exemplo de consumo do receitaws:
```pascal
//https://receitaws.com.br/v1/cnpj/{cnpj}
procedure ExemploReceitaWS(ACNPJ: string); 
begin
  with TDAOClientREST.Create('https://receitaws.com.br/v1/') do
    try
      Resource('cnpj')
        .AddHeader('', ACNPJ)
//        .MemTable(FDMemtable)
//        .Grid(StringGrid1)
        .Get;
    finally
      Free;
    end;
end
```

Exemplo com BasicAuthentication fictício:
```pascal
procedure ExemploBasicAuth(aBaseURL, aUsuario, aSenha: string); 
begin
  with TDAOClientREST.Create(aBaseURL, aUsuario, aSenha) do
    try
      Resource('endpoint')
//        .MemTable(FDMemtable)
//        .Grid(StringGrid1)
        .Get; //.Post; .Put; .Patch; .Delete;
    finally
      Free;
    end;
end
```