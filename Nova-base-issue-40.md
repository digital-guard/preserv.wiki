Transferindo as cópias das jurisdições (para nao sobrepor)
```sh

pg_dump -t lixo_jur -t lixo_jurgeom  postgres://postgres@localhost/dl03t_main  | psql postgres://postgres@localhost/dl99t_main
```

O certo é usar FDW em comando de simples clone. O script de clonagem precisa dar na base origem e então ser instalado na base destino.
