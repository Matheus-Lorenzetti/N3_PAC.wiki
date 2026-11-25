# Deploy

Como o sistema é publicado e como voltar uma versão.

## Ambientes

| Ambiente | Site | Banco e função |
| --- | --- | --- |
| Desenvolvimento | `npm run dev`, em http://localhost:5173 | Supabase local, no Docker |
| Produção | https://n3-pac.vercel.app (Vercel) | Projeto do Supabase na nuvem |

O passo a passo para montar o ambiente de desenvolvimento está no [docs/setup.md](https://github.com/Matheus-Lorenzetti/N3_PAC/blob/main/docs/setup.md).

## Site

O site é publicado pela integração do GitHub com a Vercel:

- Cada **push no `main`** gera uma nova versão de produção.
- Cada **pull request** gera uma prévia em um endereço próprio. Se o build falhar, a versão de produção não muda.

O build é o `npm run build`, que confere os tipos (`tsc -b`) e gera os arquivos (`vite build`). O arquivo `vercel.json` manda todas as rotas para o `index.html`, porque a navegação é feita no navegador.

Antes de enviar uma mudança:

```powershell
npm run lint
npm test
npm run build
```

### Variáveis de ambiente

| Variável | Onde fica | Para quê |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | `.env.local` (desenvolvimento) e `.env.production` (produção) | Endereço do Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | os mesmos arquivos | Chave pública do Supabase |

A chave pública pode ir para o navegador: quem protege os dados são as regras de acesso do banco. O `.env.local` fica fora do git.

## Banco de dados

O schema é versionado em `supabase/migrations/`: cada mudança é um arquivo novo. Para aplicar na nuvem as migrações que ainda não foram aplicadas:

```powershell
npx supabase login
npx supabase link
npx supabase db push
```

## Edge Function

A função `otimizar-rota` é publicada pela linha de comando:

```powershell
npx supabase functions deploy otimizar-rota
```

As chaves do OpenRouteService ficam em segredos do Supabase, nunca no repositório:

```powershell
npx supabase secrets set ORS_API_KEY=chave-principal
npx supabase secrets set ORS_API_KEY_2=chave-reserva
```

A segunda chave é opcional e só é usada quando a cota do dia da primeira acaba.

## Voltar uma versão

| O que deu problema | Como voltar |
| --- | --- |
| Site | No painel da Vercel, promover a versão anterior para produção. Ou reverter o commit com `git revert` e enviar para o `main` |
| Edge Function | Voltar o arquivo no git e publicar a função de novo |
| Banco | Criar uma migração nova que desfaz a mudança. Migrações já aplicadas não são editadas |

## O app se atualiza sozinho

Depois de um deploy, os navegadores abertos pegam a versão nova sem ninguém recarregar: o app confere a cada 2 minutos se saiu versão nova e recarrega quando a tela está parada. No celular do motorista, a rota continua de onde estava.
