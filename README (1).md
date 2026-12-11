# Gestão de Imóveis – SMS Cuiabá

Sistema de consulta e cadastro dos imóveis da Secretaria Municipal de Saúde de Cuiabá
(próprios, alugados e cedidos). Tela em um único arquivo (`index.html`), dados no Supabase.

**Este repositório é público. Não envie planilhas, `imoveis.json` nem dados de contratos para cá.**
Os dados ficam só no Supabase, protegidos por login.

## Publicar no GitHub Pages
1. Envie `index.html` e este `README.md` para a raiz do repositório.
2. Em Settings > Pages, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`.
3. O endereço será parecido com https://francielymfuncional.github.io/imoveis.saude/

## Pessoas e permissões
- Crie a pessoa em Supabase > Authentication > Users > Add user.
- Dê o papel na tabela `perfis` (SQL Editor):

```sql
insert into public.perfis (user_id, papel, nome)
select id, 'editor', 'Nome da pessoa' from auth.users where email = 'email@exemplo.com';
```

Papéis: `admin` (tudo, inclusive excluir e importar), `editor` (ver, cadastrar e editar),
`consulta` (só ver). Quem não tem papel não vê nenhum dado.

## Carga inicial
Entre como administrador e use "Importar JSON" com o arquivo `imoveis.json` (guardado fora do repositório).

## Anexos (documentos e fotos)
Dentro de cada imóvel, a seção "Anexos" permite enviar vários arquivos de uma vez (fotos, PDF, Word, Excel).
Os arquivos ficam no Supabase Storage, em pasta privada (bucket `anexos`): só quem está logado e tem papel abre os arquivos.
Para imóvel novo, salve primeiro; a tela continua aberta para anexar.
