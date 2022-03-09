Existem APIs de acesso direto e softwares (ex. Perl ou Python) para a coleta.

## Exemplos de API direta

### Listagem por pasta

### Listagem por commit
```sh
curl   -H "Accept: application/vnd.github.v3+json"   https://api.github.com/repos/digital-guard/preservCutGeo-BR2021/git/trees/15c8490aaff00c0fa45e07ad15d6ad7914d11845
```

## Softwares
* https://github.com/cli/cli/issues/2220
* https://gist.github.com/seveas/4318006

## Comandos

`/var/gits/_dg/preserv$ git ls-files` 