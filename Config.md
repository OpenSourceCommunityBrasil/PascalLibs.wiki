[Home](https://github.com/OpenSourceCommunityBrasil/PascalLibs/wiki) \> Config
# Config

### Units de criação de banco de dados de valores de configuração no padrão `chave:valor`

| DataSet Engine | Versão Delphi | Versão Lazarus |
|----------------|:-------------:|:--------------:|
| FireDAC | XE3+ | N/A |
| SQLDB | N/A | 2.0+ |
| Zeos | XE3+ | 2.0+ |

### Recursos:
<table>
<tr>
<th>Função</th>
<th>Descrição</th>
</tr>
<tr>
<td><b>ClearDatabase</b></td>
<td>Deleta todos os dados e refaz o banco de dados de config.</td>
</tr>
<tr>
<td><b>getValue (pKey: string): string</b></td>
<td>Retorna um valor baseado na chave <b><i>pKey</i></b> informada.</td>
</tr>
<tr>
<td><b>LoadConfig : TJSONObject</b></td>
<td>Instancia um objeto <b><i>TJSONObject</b></i> e devolve nele os dados.</td>
</tr>
<tr>
<td><b>LoadForm(aForm: TForm)</b></td>
<td>Varre o form indicado por parâmetro e altera a propriedade valorada do controle de acordo com o seu nome.</td>
</tr>
<tr>
<td><b>SaveForm(aForm: TForm)</b></td>
<td>Varre o form indicado por parâmetro e salva no banco os dados onde a <b><i>chave</b></i> é o nome do controle e <b><i>valor</b></i> é a propriedade valorada dele.</td>
</tr>
<tr>
<td><b>UpdateConfig (aJSON: TJSONObject)</b></td>
<td>Atualiza os dados ou grava novos baseados no <b><i>JSONObject</i></b> informado.</td>
</tr>
<tr>
<td><b>UpdateConfig (aKey, aValue: string)</b></td>
<td>Atualiza ou grava o par informado por parâmetro.</td>
</tr>
</table>

### Exemplos:

<details>
<summary>Exemplo antigo de uso para leitura:</summary>

```Delphi
procedure TfConfig.CarregaConfig;
var
  cfg: TSQLiteConfig;
  JSONObj: TJSONObject;
  I, J: Integer;
begin
  cfg := TSQLiteConfig.Create;
  JSONObj := cfg.LoadConfig;
  try
    if JSONObj.Count > 0 then
      with Self do
        for I := 0 to pred(ComponentCount) do
        begin
          if (Components[I] is TLabeledEdit) then
            (Components[I] as TLabeledEdit).Text :=
              JSONObj.GetValue((Components[I] as TLabeledEdit).Name)
              .ToString.Replace('"', '');

          if (Components[I] is TValueListEditor) then
            for J := 1 to pred((Components[I] as TValueListEditor).RowCount) do
              (Components[I] as TValueListEditor).Cells[1, J] :=
                JSONObj.GetValue((Components[I] as TValueListEditor).Keys[J])
                .ToString.Replace('"', '');
        end;
  finally
    JSONObj.Free;
    cfg.Free;
  end;
end;
```
</details>

Exemplo de uso para leitura:

<table>
<tr>
  <th>Exemplo 1</th>
  <th>Exemplo 2</th>
</tr>
<tr><td>

```Delphi
procedure TfConfig.CarregaConfig;
var
  cfg: TSQLiteConfig;
begin
  cfg := TSQLiteConfig.Create;
  try
    cfg.LoadForm(Self);
  Finally
    cfg.Free;
  end;
end;
```

</td><td>

```Delphi 
procedure TfConfig.CarregaConfig;
begin
  with TSQLiteConfig.Create do
  begin
    LoadForm(Self);
    Free;
  end;
end;
```

</td>
</table>

<details> <summary> Exemplo antigo de uso para gravação: </summary>

```Delphi
procedure TfConfig.SalvaConfig;
var
  cfg: TSQLiteConfig;
  JSONObj: TJSONObject;
  I, J: Integer;
begin
  cfg := TSQLiteConfig.Create;
  JSONObj := TJSONObject.Create;
  try
    with Self do
      for I := 0 to pred(ComponentCount) do
      begin
        if Components[I] is TLabeledEdit then
          JSONObj.AddPair((Components[I] as TLabeledEdit).Name,
            (Components[I] as TLabeledEdit).Text);

        if (Components[I] is TValueListEditor) then
          for J := 1 to pred((Components[I] as TValueListEditor).RowCount) do
            JSONObj.AddPair((Components[I] as TValueListEditor).Keys[J],
              (Components[I] as TValueListEditor).Cells[1, J]);
      end;
    cfg.UpdateConfig(JSONObj);
  finally
    JSONObj.Free;
    cfg.Free;
  end;
end;
```
</details>

Exemplo de uso para gravação:

<table>
<tr>
  <th>Exemplo 1</th>
  <th>Exemplo 2</th>
</tr>
<tr><td>

```Delphi
procedure TfConfig.SalvaConfig;
var
  cfg: TSQLiteConfig;
begin
  cfg := TSQLiteConfig.Create;
  try
    cfg.SaveForm(Self);
  Finally
    cfg.Free;
  end;
end;
```

</td><td>

```Delphi
procedure TfConfig.SalvaConfig;
begin
  with TSQLiteConfig.Create do
  begin
    SaveForm(Self);
    Free;
  end;
end;
```

</td>
</table>