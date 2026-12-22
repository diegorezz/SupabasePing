# SupabasePing

## Problema
Projetos no plano gratuito do Supabase podem ser pausados por inatividade.

## Solução
Um workflow do GitHub Actions faz uma consulta à API a cada 3 dias do mês, às 12h UTC, e também pode ser executado manualmente.

## Configuração
1. Crie o secret `SUPABASE_ANON_KEY` em Settings > Secrets and variables > Actions.
2. Ajuste a URL do projeto e a tabela em `.github/workflows/ping-supabase.yml`.

## Segurança
A chave fica em um secret do GitHub, fora do código.
