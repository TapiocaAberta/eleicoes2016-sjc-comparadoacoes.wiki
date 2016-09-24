```php
'rotas' => [
    'eleicoes' => '/v1/eleicao/eleicao-atual?idEleicao=:eleicaoId',
    'municipios' => '/v1/eleicao/buscar/:uf/:eleicaoId/municipios',
    'cargos' => '/v1/eleicao/listar/municipios/:eleicaoId/:cidadeId/cargos',
    'candidatos' => '/v1/candidatura/listar/:ano/:cidadeId/:eleicaoId/:cargoId/candidatos',
    'partidos' => '/v1/eleicao/:eleicaoId/:cidadeId/4/partidos',
    'canditado' => '/v1/candidatura/buscar/:ano/:cidadeId/:eleicaoId/candidato/:candidatoId',
    'candidato_cnpj' => '/v1/prestador/consulta/:eleicaoId/:ano/:cidadeId/:cargoId/:partidoId/:candidatoId/:candidatoId',
    'candidato_cnpj_receitas' => '/v1/prestador/consulta/receitas/:eleicaoId/:empresaId/:prestacaoContasId',
    'candidato_cnpj_despesas' => '/v1/prestador/consulta/despesas/:eleicaoId/:empresaId/:prestacaoContasId',
    'candidato_foto' => '/v1/candidatura/buscar/foto/:eleicaoId/:candidatoId?x=:cacheId'
]
```