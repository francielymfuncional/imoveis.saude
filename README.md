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
1. Crie o login da pessoa em Supabase > Authentication > Users > Add user.
2. No sistema, entre como administrador e abra **Pessoas**. A pessoa aparece como "Sem acesso": escolha o papel e clique em Salvar.

Papéis: `admin` (tudo, inclusive pessoas, exclusões e importação), `editor` (ver, cadastrar, editar e anexar),
`consulta` (só ver). Quem não tem papel não vê nenhum dado. O banco não deixa o sistema ficar sem administrador:
para passar a administração, dê o papel de administrador à nova pessoa antes de mudar o seu.

O primeiro administrador ainda precisa ser criado por SQL (uma vez só):

```sql
insert into public.perfis (user_id, papel, nome)
select id, 'admin', 'Nome da pessoa' from auth.users where email = 'email@exemplo.com';
```

## Carga inicial
Entre como administrador e use "Importar JSON" com o arquivo `imoveis.json` (guardado fora do repositório).

## Anexos (documentos e fotos)
Dentro de cada imóvel, a seção "Anexos" permite enviar vários arquivos de uma vez (fotos, PDF, Word, Excel).
Os arquivos ficam no Supabase Storage, em pasta privada (bucket `anexos`): só quem está logado e tem papel abre os arquivos.
Para imóvel novo, salve primeiro; a tela continua aberta para anexar.
- Fotos ganham uma miniatura (cópia pequena) e aparecem em grade; clique para abrir a original.
- O campo "Descrição ou grupo" agrupa os arquivos (ex.: "Vistoria de dezembro/2026").
- **Enviar arquivos em lote** (editor e admin): escolha vários arquivos ou uma pasta; o sistema sugere o imóvel
  pelo nome do arquivo ou da pasta e você confere antes de enviar.

## Histórico
Toda inclusão, alteração e exclusão de imóvel, anexo e permissão fica registrada (quem, quando, o que mudou).
Cada imóvel mostra o seu histórico; o administrador vê o histórico geral no botão **Histórico**.
